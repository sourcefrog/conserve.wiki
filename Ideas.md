# Conserve development ideas

(This doc contains things that are too vague or too early to be in
the issue tracker, or broader dicsussion of things that are there.)

## Plain text progress

When running without a tty, logging every file to stdout will be excessive and
slow. Perhaps we should have a progress mode where we render a single line,
something like the progress bar, every 10 or 30 seconds, so some progress is
visible.

## Speed up check for existing blocks

Incremental backup checks that referenced blocks are present,
which is a good idea but seems to spend a lot of time in stat
calls.

## Readahead

When reading from either a local tree or a stored index, we could read-ahead to
overlap IO, decompression, and deserialization. (This isn't obviously a big
performance driver at the moment, though.)

I think we could have a generic `ReadAheadIterator` that takes an iterator that
is `Send` or similar, and returns items that are `Send`. Then just push them
into a synchronous channel of given capacity.

## gc

Read all blocks that are present. Read all blocks that are referenced.
Delete blocks that aren't referenced.

Doing it in this order should be safe even if new index hunks are being
written in parallel (although I still wouldn't recommend it.)

However, we should rarely have unreferenced blocks: the most plausible case is
due to an interrupted backup. So, deleting them is perhaps not very important.

## Delta indexes

Incremental backups still write a full copy of the index, listing all the
entries in the current tree. This in practice seems to work pretty reasonably,
with an index only about 1/1000th the size of the tree. (For each file there's
about 100 bytes in the name and block references.)

(I used to think this would be very important, but experience seems to show it's
not so much.)

We could add a concept of higher-tier versions, that record only files stored
since a basis index.

1. An index concept of a whiteout.

1. A tree reader that reads several indexes in parallel and merges them.
   (Something much like this will be needed to read incomplete trees.)

1. A tree writer that notices only the differences versus the parent tree,
   and records them, including whiteouts.

It seems like we'd need some heuristic for when to make a delta rather than full
index. One possibility is to look at the length of the previous delta index: if
it's getting too long (perhaps 1/4 of the full index?) then just store a full
index.

## Validate

Validation checks some invariants of the format, to catch either bugs or issues
originating in the environment, like disk corruption.

Perhaps more of the work here is in creating tests that make variously
broken archives and validate them - positive cases for validation.

What bugs are actually plausible? What failures could be caused by interruption
or machine crash or other likely underlying failures?

How much is this similar to just doing a restore and throwing away the results?

* For the archive
  * [done] No unexpected directories or files
  * [done] All band directories are in the canonical format
* For every band
  * The index block numbers are contiguous and correctly formated
  * No unexpected files or directories
* For every entry in the index:
  * Filenames are in order (and without duplicates)
  * Filenames don't contain `/` or `.` or `..`
  * The referenced blocks exist
  * (Deep only) The blocks can be extracted and they reconstitute the expected hash
* For the blockdir:
  * No unexpected top-level files or directories
  * Every prefix subdirectory is a hex prefix of the right length
  * Every file inside a prefix subdirectory matches the prefix
  * There are no unexpected files or directories inside prefix subdirectories
  * No zero-byte files
  * No temporary files
* For every block in the blockdir:
  * [done] The hash of the block is what the name says.
  * All blocks are referenced by one index

Should report on (and gc could clean up) any old leftover tmp files.

## Better ignore patterns

* `--ignore .git` should probably ignore that anywhere in the tree. At present
  it'll try and fail to match the whole path.

  Perhaps this should be the same as gitignore <https://git-scm.com/docs/gitignore>.

  This might require a change from <https://docs.rs/globset/0.4.2/globset/> that
  we use at present.

## Error handling

Clean message, and test for it, when the archive directory just doesn't exist.

## Internal cleanups

* Refactor text formatting into being part of the UI rather than within the CLI?

* Add a 'high-level' module similar to the CLI, but not coupled to it?

* Report warnings by failures/errors that are passed to the UI rather than
  returned.

## Semi-incremental backups

Write a full index, but look at the previous index to get hints for the hashes of
files, or where they're stored.

Two variants:

* If the file metadata is unchanged, assume the hash and addresses are unchanged.
  Just copy the index entry from the previous index.

* Do hash the new file, even if the mtime hasn't changed. If the hash is the same,
  copy the addresses. This'll be a bit more efficient in at least two cases:

  * A small file was combined into a block: we can reference the old one even if
    the exact combination would be different.

  * For a large file we avoid also hashing every block.

## Purge old versions

Pretty easy, just delete the subdirectory. Does require checking there are no
children - or optionally delete all the children.

1. Delete incomplete old versions.

1. Delete specifically named old versions.

## Auto-prune according to some retention policy

How is the policy defined? Maximum age (per level?) Maximum number of versions
per level? Remove excessively frequent backups?

## Diff backup against source

It'd be really nice to account for which changes might have been due to later
changes in the source:

* Files are different and the file in the source is newer.

* File is missing from the source and potentially deleted since the backup
  was created.

Perhaps run a named command (like `diff`) on files that differ.

## Refactor of the UI

I'm not sure there's a really meaningful difference between the `color` and
`plain` UIs: both are essentially text UIs.  Perhaps the user visible options
should be `--color=auto` and `--progress=auto`, and it's all the same text
UI. It can contain a progress bar, or a progress sink that does nothing if
it's turned off or the terminal doesn't support it. And similarly for drawing
colors if possible and wanted, and not otherwise.

## Fancy UI seems to have some performance impact

Backup with a color UI is slower than without. Maybe due to contention for
locks? Should we have a separate thread just to show UI updates?

I want to avoid having threads that could be doing useful work stalling waiting
to update the Report, or even worse drawing to the terminal.

It might help to use atomic ints for the counters (when they're stable) rather
than locking and unlocking.

It's probably not the cause of any slow down, but
I'm not sure the `Sizes` struct really helps, because some things such as
source files don't have an easy compressed size.

## Better progress bar

* Show a progress bar during initial measurement of the source tree.

* Don't measure the source tree when the progress bar is turned off. (And
  maybe provide an option to skip this even when progress is one, or is that
  too much complication?)

For backup, and probably also for restore, it'd be better to calculate
completion fraction based on percentage of bytes, rather than files. Walking
the source tree, or even the stored tree, to get this, should be acceptably
cheap. (For the source tree, not much more than listing the tree.) Obviously
some files might go faster than others if their data is already stored, but
that's fine.

Ideally should show some of these:

* Bytes read (uncompressed source) and written (compressed and after deduplication)
* Current filename
* Progress within the current file (if that's known, but this will be complicated
  with parallelism)

This could, at least on Unix, be even fancier by using terminfo to scroll up the
region above the bar, leaving the bar there.

## Progress bar modes?

In some cases we know the number of files or bytes to be processed; in others
not.

Perhaps it's best to just always get the total number of bytes up front,
including for restore and validate?

We do need a mode while we're still counting, when the total isn't known,
and if pre-measuring is turned off we could stay in this mode.

## Performance

* Use minimal compression on files whose name indicates they're already
  likely to be compressed (jpg, mpg, mp3, gz, etc)

* Try <https://github.com/TyOverby/flame> flamegraph profiling.
  (May not be useful if the compression/hashing/etc is very tightly
  interleaved?  But we can still try.)

## Problem reporting infrastructure

* Change log/error statements to use `report`
* Make a macro like `try!` that logs when it sees an error?
* Errors to stderr rather than stdout?
      Hard to reconcile with use of terminal for colored errors.

## Store/restore metadata

* mtime
* x-bit
* permissions, owner, group - maybe shouldn't be on by default?

Backup with `O_NOATIME`?

Being unable to set the group or owner should be a problem that's by default
only a warning.

## Partial restore

Restore only a named subdirectory or file.

This should also restore the parent directories with the right permissions, but
also not complain if they already exist.

## Restore incomplete band

If asked to restore an incomplete band, act analogously to resuming a backup:

* Restore to the end of the index of the incomplete band.
* Give a warning.
* Seek in the previous index to just after the last successfully read
  file, and continue restoring from there.
* Repeat this as long as necessary until you reach the end of a complete
  band.

This'd be nice to have but it tends to bias towards having freshest
copies of the alphabetically first files, which is not so great. Before doing
this we should resume interrupted backups, to avoid that effect.

After doing this, it's safe for `restore` to choose the most recent band
even if it's incomplete. Similarly `ls` etc.

## Split across blocks

* Store block hash, start, length, as distinct from the file's own hash
* Insert block-splitting layer

## Robustness

* Test handling of various broken archives - perhaps needs some scripts
  or infrastructure to construct them
* decompression failure
* missing block
* bad block
* missing index file
* File is removed during reading of index

## Testing

* Add more unit tests for restore.
* Interesting Unicode names? (What's interesting?)
* Filenames that cause trouble across Windows/Unix.
* Test performance of block storage by looking at counts: semi-white-box
  test of side effects
* Filesystem wrapper to allow injecting faults
* Detection of corrupt block:
  * Wrong hash
  * Decompression fails
* Helper to compare trees and show diff
* Helper for blackbox tests: show all output if something fails in the test.
      (Is it enough to just print output unconditionally?)
* Rename `testsupport` to a seperable `treebuilder`?

## Resume interrupted backup

* Detect there's an interrupted band
* Look at what index blocks are already present
* Find the last stored name from the last stored index block
* Maybe check all the data blocks from the last index block are actually stored,
  to know that the interruption was safe?
* Resume from that filename

## Parallelism

Both reading and writing do a lot of CPU-intensive hashing and de/compression,
and are fairly easy to parallel.

Parallelizing within a single file is probably possible, but doing random
IO within the file will be complicated, especially for non-local filesystems.
Similarly entries must be written into the index in order: they could arrive
a bit out of order but we do need to finish one chunk at a time.

However it should be easy to parallelize across multiple files, and index
chunks give an obvious granularity for doing this:

* Read a thousand filenames.
* Compress and store all of them, generating index entries in the right order.
  (Or, sort the index entries if necessary.)
* Write out the index chunk and move to the next.

It seems like it'll fit naturally on Rayon, which is great.

I do want to also combine small blocks together, which means the index entry
isn't available immediately after the file is written in, only when the chunk
is complete. This could potentially be on a per-thread basis.

## Backup multiple source directories

It seems like `conserve backup ARCHIVE ~/src/conserve ~/src/conserve.wiki`
ought to work, and create a similar result to as if we backed up `~/src`
containing only those two subdirectories.

However this introduces several hairier cases:

* What if they're not in the same parent directory?
* What if some have the same last name component?

Perhaps this is best considered as sugar for:
backup the tree starting at their common
ancestor, but exclude everything other than the named directories.

Doing so would mean that adding another directory with a different common
ancestor, would case everything to move.

Perhaps there should be an option for the base directory.

## Security

* Salt the hashes to avoid DoS collision attacks, and to enable encryption.
  (Store the salt in the base tier? Requires version bump.)
* Asymmetric encryption? Perhaps better to rely on the underlying storage?
* Signing?

## Cloud storage

* VFS abstraction
  * Make this a separate Rust package?
* `conserve replicate` to copy bands from an archive without changing the content?
  * Like an ordering-aware `gsutil rsync` or `rsync`
* Test on GCS FUSE
* For remote or slow storage, keep a local cache of which blocks are present?

## Performance on large files

Let's remember something about files we saw recently in the current band,
or the previous band.

If we see a file with the same size, let's see if it has the same hash. If it
does, we know we can reuse all the same addresses, without needing to hash
each block individually.

This should be cheap because we have to hash every stored file, anyhow. It does
mean waiting to do the per-file hashes, that could otherwise be started earlier,
and it means reading the file twice, which might be a risk for correctness.
Perhaps we'd have to hash the whole file twice, which'd be ugly.

Alternatively: given the hash of the whole file, we could specifically find the
address of the trailing short block, which would otherwise be duplicated.
At the point we're trying to write it, we'll know the hash of the whole file,
and the length of the short block. It must be (barring hash collisions)
the same as the final block at the end of any other file with the same hash.

This will do well on a tree containing multiple copies of a large file with
a trailing short block, which is perhaps not a negligible case.

## Questionable features

* Store inode numbers and attempt to restore hard links
* Store file types other than file/dir/symlink

- How can we avoid every user needing to manually configure what to
  exclude?  Perhaps the OS can ship suggested exclusion lists that match the
  apps?

- Exclude files from future backups but don't mark them as deleted

- Eventually, rdiff compression only on large files

- Prioritize some important files, rather than working in filesystem
  order?  Or maybe have a top tier that's masked to include only some
  important files.

- Stage blocks to go to the server locally; pipeline uploads.  Eventually,
  completely pipelined everything: write all backups to local disk (if you
  have space and configure it that way) and then move them up to the cloud
  in the background.

## UI

Goals:

 * accumulate all actions so they can easily be compared to expected
   results at the end of a test

 * show them in nicely formatted text output, eg with indenting,
   color or tabulation, not just log output

 * stream output rather than waiting for the whole command to finish

 * perhaps later support a gui

 * ui interactions can be externalized onto pipes

 * show progress bars, which implies knowing when an operation starts
   and ends and if possible how many items are to be processed

 * simple inside the main application code

 * not too many special cases in the ui code

Emit fairly abstracted events that can be mapped into a ui, or just
emitted to stdout.  Maybe emit them as (ascii?) protobufs?

Human strings are internationalized: this should be done strictly in
the UI layer.  Debug/log strings can be emitted anywhere and don't need
i18n.

XXX: is it enough, perhaps, just to use logging? Perhaps that's the
simplest thing that would work, for now, enough to do some testing?
Open questions:

 * Transmit the actual text to be shown to the user, or some kind of
   symbol?  Text is enough to test it, but not so good for reformatting
   things.

## Alarms

When Conserve hits something unexpected in the environment, the core code will
signal an *alarm*, and then attempt to continue.  The alarms are structured
and can be filtered.  The default handlers will try to balance safety
vs completion, but they can be customized.  In particular, you can tell
it to accept everything and try hard to continue, so you have the best chance
of recovering something from a damaged backup.

This is somewhat similar to Python's warnings module, but a different
implementation, because Python is so tied to the warnings being about code.

Fields:

 - *area*: source, archive, band, block, restore
 - *condition*:
   - missing
   - ioerror
   - denied: permissions error from the OS
   - corrupt: protobuf deserialization failed, etc
   - mismatch: hash is not what a higher-level object says it should be
   - exists: a file to be written already exists
 - *filename*
 - *message* - only what can't be stored elsewhere

Handling options:
 - abort
 - continue (with a warning)
 - ask (interactively; perhaps not very useful in a long backup)
 - suppress (with only a debug message)

The default should probably (?) be to abort on almost everything, except perhaps
not on source alarms.

It should be possible to get a summary, and machine-readable details of alarms
fired.

## Return codes and result reporting

It's bad if a backup aborts without storing anything because of a footling
error: it may be some unimportant source file was unreadable and therefore
nothing was stored.  On the other hand, it's also bad if the backup apparently
succeeds when there are errors, because the file that was skipped might have
actually been the most important one.

Therefore there need to be concise and clear summary results, that can be
read by humans and by scripts reading the output, and an overall one-byte
summary in the return code.

Possible return codes:

 - everything was ok (0)
   - no alarms at all
   - backup completed

 - backup completed with warnings:
   - some source files couldn't be read?
   - every source file that could be read has been stored

 - backup completed but with major warnings:
   - some already stored data seems to be corrupt?

 - fatal error
   - bad arguments, etc
   - unexpected exception

We also need to consider the diff, verify, validate cases:

 - some data is wrong or missing, but it may still be possible to restore
   everything (eg a hash is wrong)
 - some data is wrong or missing so at least some files can't be restored
 - the source differs from the backup, in ways that might be accounted for by
   changes since the date of the backup
 - the source differs from the backup, with those changes apparently dating
   from before the backup was made
