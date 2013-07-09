Delta compression (eg by librsync) would be a way to avoid transmitting redundant data:

 * similar contents between different files in one version
 * similar content between different versions of the same file

This is beneficial because:
 * storing data has a cost 
 * smaller backup blocks will be faster to upload
 * more compact storage may allow you to store more versions in a particular amount of space

However there are counterarguments:
 * computing the delta requires reading some information about what's already stored
 * tends to make the storage more fragile: more of it has to be present and correct to read any file
 * more IOs to bring back any single file
 * if, like Duplicity, we retrieve only the delta signatures from the server, there's a small possibility of a false positive and data will be lost