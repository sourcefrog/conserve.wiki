# Split by blocks

One concept was to always store changed files entirely, but this will do
poorly when backing up databases or VM images or other such files that are 
commonly edited in place.

librsync's approach of a sliding window may no longer be a good fit: insertions 
that move the rest of the file along would be slow to do locally and may be rare.

## Design sketch

We set a parameter for 'ideal data block size', `BLKSZ`, considering retrieval latency etc,
at for example 1MiB or 8MiB. (We will normally form blocks prior to compression, so the 
actual stored size may be 0-70% less, or even much less in rare cases of very gassy 
blocks.)

Files are broken into `BLKSZ` blocks. Full-size blocks are compressed then stored 
named by the hash of their block.

There may be a short block: either an entire small file, or the tail of a long file.
These are concatenated into another block, remembering the start position and length. 
Once that tail block approaches `BLKSZ`, it too is compressed and stored.

Thus there is a software layer that just stores content-addressible blocks, and can check 
they have the expected hash. It needs to be able to quickly check whether a block 
is already present, by checking if the file exists.

We would probably then have a single hash-addressed store per top-level layer, or
(at the cost of a bit more duplication and lookup time) per layer. That would 
allow discarding layers without walking looking for all references.

With any data directory format, we might want to create subdirectories to avoid 
an excessive number of entries in any directory. It's a bit hard to know in advance 
how many to create. Perhaps it's better to hand this over to the filesystem: 
ext4 should scale to a large number of files per directory with htrees on. OS X HFS may
do worse however. This could be a per-layer option.