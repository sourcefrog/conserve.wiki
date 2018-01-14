## Principles

Let's say we'll keep the principle that data once written is not handled or rearranged until it is purged.  I find this very attractive: every time it's rewritten there is some chance of a bug, some chance the filesystem will crash at an inopportune time, some chance of an IO error.  Data at rest can be lost too but it is less at risk.

There are some other goals around how data is purged: it should not need a global lock on the archive, because that also is hard to do totally safely on weakly consistent filesystems.  In the absence of a lock it should be safe against other processes simultaneously writing into the archive.  It should not require walking the entire index, or multiple indices.

The implication _seems_ to be that blocks are stored such that we can tell which indices can possibly reference them, so they are deleted only when

## Problems with bands

In Conserve 0.3 we have a hierarchy of bands, where the index for a particular backup can refer to blocks from any of the ancestor bands.  For example, there might be one annual tier, one monthly, one weekly, and one daily.

Assume that a band is written into the annual tier on the first of January.  A problem with this approach is that a new file written on the 2nd of January and then unchanged will need to be copied into every monthly band, so we would end up with 11 replicas of those blocks.  This compares badly to other deduplicating backup systems and even if we say that robustness is primary it seems like a high price to pay.

Why are we replicating that block 11x?  Why not just store all data into the annual band?  Because we want to be able to retire the monthly bands when they're no longer needed and free up some space.  However, storing the blocks 11x so that we can later delete them is not a good tradeoff.

## An alternative

If we knew data would never be retired, we could just have a large global block pool with no deletions and this would be, trivially, safe with regard to deletions (which never happen.)  But this is not quite feasible: we do need a way to expire data.

Suppose we committed up front to a certain backup scheme, for example: _retain weekly backups forever, daily backups for a month, hourly backups for a week_.

Then we create three tiers corresponding to the period on which data is retired: `t0` never expires, `t1` expires after a month, `t2` expires after a week.  During a weekly backup we write blocks to `t0`, etc.  Tiers that never expire have only a single pool, which grows without bound.  Tiers that will expire after period *P*, we create a new pool within that tier every *P/2* time, and we discard the pool older than *P*.

This should mean each block is stored at most twice: in the active and the old pool in any particular tier.  Long-lived files should migrate to the bottom tier and stay there, and be stored only once.

This scheme seems to work best when the bottom tier is set to never expire, because most long lived files (and some short-lived files) will end up being stored there, only once.  Is this realistic?  Perhaps it is, and we would be happy to keep a copy at least at infrequent intervals of everything generated from a machine for the life of that machine, or for the life of the backup medium.

It would be possible to instead have the bottom tier turn over say every year, but in this approach we would then end up storing a full copy every *P/2*, and the bottom tier will on average hold two copies of the whole tree.  In that case we'd come back to saying, perhaps it's easiest just to store the bottom tier forever: it may use no more space in many scenarios.

Or, perhaps rather than starting a new pool for the bottom tier, you would want at that time to just start a new backup to new larger media.

The difference versus the previous approach is that there can be multiple backup versions sharing a single block pool.

Question: then how do we know which pools apply to a given backup? Perhaps they can also be explicitly nested, but allowing for multiple indexes per pool.


## Another view

Let's take a step back from particular structural choices. There are two underlying objects arranged into some kind of graph: block directories, and indexes.

Both can potentially be incremental relative to an underlying object of the same type. An index can either list all the files in the tree, or an incremental index can list the changes and deletions relative to a previous index. Similarly, a block directory can include all the relevant blocks, or only the blocks not included in some parent block directory. (In the case of block directories we could potentially have more than one parent, though I don't contemplate this at present.)

An index has some associated block directory, in the ancestry of which all the blocks mentioned in that index can be found.

My earlier assumption, which carries through to the format in 0.4, is that the indexes and block directories are 1:1, but that could be relaxed. That is, each band contains one index and one blockdir. We could have one block directory with any number of indexes.

I still wish to keep the conservative property that files, once written, are never rewritten or moved.

The blockdirs form a forest of trees, as do the indexes. The base assumption of indexes per blockdir makes the two trees homomorphic, although we might choose a looser relationship. The root of each tree is a complete backup, and the other nodes are incremental backups.

The challenge is to define an algorithm for laying out the trees that optimizes several properties:

* Minimum *duplication* of storage. Ideally, when a file is written and remains unchanged for some time, its blocks are stored only once.

* Minimum *lookup* operations. To find a block, or to check if a block is already stored, we must look in the whole ancestry of blockdirs. To reconstruct an index or to write an incremental index, we must read the whole ancestry of indexes.

* Flexibility to *delete* no-longer-needed data. We can only delete a blockdir, or an index, when all its descendants are deleted, otherwise they will be broken.

Interestingly, deletion seems more necessary, the more duplication there is and therefore the more quickly the archive will fill a disk, or drive up cloud storage costs. However even with no duplication, deletion is desirable to remove blocks from old files not present in recent trees, and potentially there is a positive business reason not to retain old data indefinitely.

It might be interesting to add a command that measures the amount of block-level duplication across an archive, defined (perhaps) as the total size of stored blocks, divided by the total size of unique blocks. (Probably measuring the compressed sizes.)

At one extreme, every node is stored as a root and there are no incremental backups. (This is how Conserve 0.4 behaves, just because nothing more has been implemented yet.) This makes both lookup and deletion very easy, at the expense of massive duplication.

At another extreme, we could have a degenerate linear tree where every band descends from the preceding band, with no branching. This would have no duplication, since any block every written can be reused. However, this will be bad for lookup times, since every version needs to be read every time. It also barely supports deletion, since we could either delete the whole archive, or only the most recent versions, which would normally be the most important to retain.

Is it possible then to describe a sweet spot between those extremes?

Some blue sky options:

* Before committing to write any particular band, scan the input and see how many blocks are new, and based on that, choose at what level to write. Few changes, and we add a leaf. Many changes and we add somewhere near the trunk or even a new root. This seems likely to make backups slow and we would anyhow have to work out just what fraction of changes should lead to what place in the tree.

* Look at the elapsed wall-clock time relative to recent backups: if it's been a long time make a lower-level band. Elapsed time is probably imperfectly but positively correlated with filesystem change. Also, it seems possible that user retention periods will relate to intervals and age.

* Populate bands in some kind of radix tree or Fibonacci sequence, regardless of timing.

Avoiding duplication argues for long chains. (And, for something more precise than that?) Or rather, when we make a backup B, it will include a certain number of new blocks. Later backups that don't descend from B will duplicate those blocks.

So another way to put it is: we're most likely to avoid duplication when a new backup chains from the most recent backup, or as a fallback it should chain from a fairly recent backup.

One concrete schedule is:

A new root only on user request. The lowest tier contains the first backup of each year, and they all chain from each other. The second tier contains the first backup of each month after January, chained along. The third tier contains each daily backup. (Potentially there's a fourth tier for multiple backups per day, but leave that aside for now.)

It could be weekly backups rather than monthly, or powers of 10 or 8 rather than the Babylonian calendar, but perhaps at this level it doesn't make any essential difference.

In this case, the first backup of 2018 will duplicate all the blocks that were in the last day of 2017, and not present in the first day of 2017, and that's potentially substantial. Similarly, each later month will contain all the blocks added since the start of the month.

A new block written during the year is stored, at most, on the day it appears, on the first day of the next month, and then on the first day of the new year, and then it remains accessible from there forever until there's a new root. So that's perhaps not terrible.

The search depth, in the worst case of December 31, is back through 30 daily backups, 11 monthly backups, and however many previous years go back to the root, perhaps at most 10. So that's 51 indexes to read in parallel, and 51 blockdirs to search, which seems a little high but not infeasible. Tuning that tier down from a 31-day month to something shorter would improve this, or perhaps inserting a weekly tier as well as (lunar?) months.

In this scheme it's possible to retire all the daily backups and keep the
months (likely?) or the months and keep the years (unlikely?). The main drawback is the years can't be retired without planning to make a new root, but perhaps that's acceptable.
