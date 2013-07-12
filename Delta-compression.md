Delta compression (eg by librsync) would be a way to avoid transmitting redundant data:

 * similar or identical contents between different files in one version
 * similar content between different versions of the same file
 * renamed files

Why?

 * Storing data has a cost.

 * All else being equal, if you write less data when making a backup, it will complete more quickly. 

 * More compact storage may allow you to store more versions in a particular amount of space

However there are counterarguments, some of which show up in problems with
Duplicity:

 * Computing the delta requires reading some information about what's already
   stored.

 * Storing the data for one file version across multiple blocks in multiple chains 
   tends to make the storage more fragile: more of it has to be present and
   correct to retrieve the file.

 * More IOs to bring back any single file, possibly with data dependencies
   preventing parallelizing them.

 * If we use librsync and retrieve only the delta signatures from the server,
   there's a small possibility of a false positive and data will be lost.  At
   least, the client would have to read back all the dependent blocks to check
   what was stored.

 * If we rely on keeping a local cache of what's on the server to get adequate speed for computing deltas, that is a point of fragility.  The cache can be stale or wrong; clients can have bugs that depend on the cache state; performance can fall off if the cache misses.

These are apparently in tension with general goals for Conserve:
 
 * Keep things simple.
 
 * Maximize the chance that at least some data can be retrieved even if the backup 
   is damaged due to Conserve bugs, problems in underlying systems, or external 
   failures.

 * Make progress backing some files up in only a short run that doesn't have
   time to do anything proportional to the size of the whole filesystem.


