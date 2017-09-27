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
