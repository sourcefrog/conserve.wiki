**Note: This is not implemented yet and not even necessarily a final design.**

# Goals

Confidentiality from Eve who can see the archive content but does not have the key. 

Eve can't see

- Filenames (or other metadata)
- Any file content
- Whether a block with a known hash is present

It is ok if Eve can see:

- When new backups were written
- How much data changed or was added from one backup to the next

(These are probably unavoidable if Eve can observe writes to the archive over time…?)

If Eve can write to the archive it is unavoidable and therefore acceptable that she can:

- Delete content, making some backups unrecoverable (although subject to usual Conserve goals to recover as much as possible from damaged archives)
- Delete some whole backups, as if they never happened

However some types of attempted tampering can and should be detected and flag an error:

- Change the contents of any block or file
- Substitute one file with another?
- Replacing the whole or part of the index from one tree with another.

## Key management

- The key can be stored in a file for noninteractive scheduled backups
- The key can optionally be stored in some kind of system keyring, so that it is somewhat harder to steal, e.g. so that it is only unlocked when the user is logged in. (At the price of only being available to make backups when the user is logged in, in that case.)
- It's important that users keep a copy of the key in a place where it will not be lost if the backup source is lost, e.g. typically not on the same machine. The key should be concisely representable as text or hex.
- Test restores or validation should allow the user to try presenting the key as if they were doing a recovery, e.g. by typing it in or using a non-default file.

## Non-goals

- Asymmetry: Write without reading the archive: incremental backups pretty much inherently require being able to read what was already written. I can somewhat conceive that an untrusted machine should not be able to read its own history but it does not seem like a very compelling case.
- Asymmetry: Read without writing. Probably better done by just denying permission to write.
- Rewriting an archive to use different keys. We could have eventually, instead, “copy trees from one archive to another, in unlike formats or encryption.”

# Key management

Generate a random key file at archive creation? Or let the user specify a password from which we generate a key by some PBKDF?

# Format concept

The format below is predicated on first migrating to format 7, which will store index hunks as hash-addressed blocks.

The high level approach is:

1. There is a single key for the archive, set at creation time and never changed.
1. Blocks are identified by keyed hashes of their content, using the archive key. 
1. (TODO)

Probably, implementation of encryption should wait until transition to format 7, which stores the index hunks as blocks, so makes everything a bit simpler.
