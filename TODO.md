# Conserve TODO

## Short-term

- Refactor text formatting into being part of the UI rather than within the CLI?
- Add a 'high-level' module similar to the CLI, but not coupled to it?
- Warn about ignores that don't start with `/` or a wildcard and so can't
  match anything?

## Organization

- Change this TODO into a list of things to do to hit particular milestones,
  plus a backlog of generally-nice things? The thematic structure isn't working
  so well for me.

## CLI and overall user stories

- [x] `conserve init`
- [x] `conserve backup`
- [x] `conserve list-sources` -- just show what would be included, in order.
- [x] `conserve list-bands`
- [x] `conserve ls` -- show contents of archive
- [x] `conserve restore ARCHIVE DEST`
  - [x] restore file contents
  - [x] restore symlinks
- [ ] `conserve measure` -- show size of source, can be used for percent progress
- [ ] `conserve validate ARCHIVE` -- check internal consistency
- [ ] `conserve diff ARCHIVE SOURCE` -- see if there are any differences
- [ ] `conserve help`
  - [x] Maybe remove the manpage (at least as a primary source) and just have help?
- [ ] `conserve purge`

## CLI infrastructure

- [x] Set return code based on problems reported

## Basic data block storage

- [x] Write some data to a data block:
  - [x] Give the writer the directory to write into.
  - [x] Make a function to generate the actual name given the hash, spreading
    across some subdirectories.
  - [x] Create and write the file when all the data is ready.
  - [x] Make the subdirectory if necessary?
  - [x] It's ok if an identical file already exists
  - [x] Use Rust [`tempfile`](https://stebalien.github.io/tempfile/tempfile/struct.NamedTempFile.html)
    `persist` rather than doing it ourselves.
  - [x] If a block data file already exists, don't bother writing it, even to
    a temp file.
- [x] Read back blocks from the block data directory.
  - [x] Validate hash when reading back.
- [x] 0-byte files should use 0 blocks.

## Performance

- [x] Faster compression <https://github.com/sourcefrog/conserve/issues/32>
  - [x] ~~Try switching from Brotli to gzip~~
  - [x] Try Snappy
- [ ] Use minimal compression on files whose name indicates they're already
  likely to be compressed (jpg, mpg, mp3, gz, etc)
- [ ] Try <https://github.com/TyOverby/flame> flamegraph profiling.
  (May not be useful if the compression/hashing/etc is very tightly
  interleaved?  But we can still try.)
- [x] Hash the data first, and if it's present, succeed without bothering
      to compress it.
      This requires holding each block in memory uncompressed until we
      decide to store it.
- [ ] For remote or slow storage, keep a local cache of which blocks are present?
- [ ] Don't load whole data files into memory, just one block at a time.
- [ ] Option to `sync` or not.

## Counters

- [x] Counters/info logs
  - eg, file was stored
  - [x] block was stored
- [x] Count compressed bytes written
- [x] Count uncompressed bytes written
- [ ] Count compressed and uncompressed bytes read
- [x] Show counters at completion of the command
- [x] Add list of known counters
- [x] Reject unknown counter names?
- [x] Prettier text representation of statistics
- [x] Timing for some sub-operations?
- [x] Separation of event counters vs sizes vs others?
- [x] Macro (or function taking a lambda) to time calling a function

## Progress bar

- [x] Show compression as eg `2.2x` rather than a percentage?
      May be less ambiguous?
- [ ] **Fix progress and logging for restore.**
  - [ ] Make it work the same way for restore as backup: don't rely on any
        backup-specific counters.
- [x] Turn off when !isatty, maybe using <https://github.com/dtolnay/isatty>.
- [ ] Show current filename: maybe 2-line output?
- [x] Integrate with logging:
      Logs should clear bar, print themselves, newline, then continue.
- [ ] Show progress within a single file?
- [ ] Disable progress for operations like `list-bands` that will use stdout
      for bulk data.
- [ ] Leave final state on screen at the end.
- [ ] Just always shows stats with `-v`, without needing `--stats`.
- [ ] Include `getrusage` in stats.

## Problem reporting infrastructure

- [x] Do we need to log typical low-level errors, or are the rust errors enough?
      No, they don't include the filename (understandable for performance)
      so aren't helpful enough.
- [ ] Report problems
- [ ] Change log/error statements to use `report`
- [ ] Add `keep_going` option?
  - Some errors are recoverable (or are warnings) and some are not.
- [ ] Make a macro like `try!` that logs when it sees an error?
- [ ] Errors to stderr rather than stdout?
      Hard to reconcile with use of terminal for colored errors.
- [ ] Maybe have Conserve-specific error types rather than `io::Error` everywhere?

## Index

- [x] Check names are valid
- [x] Name comparison function
- [x] Unify examples for validity and ordering tests
- [x] Struct for index blocks
- [x] Write across multiple files, keeping track of the last name
      written
- [x] Write index to a file
- [x] List of index entries
  - [x] Assert additions are ordered correctly
- [x] Sort names and validate ordering
- [x] Serialize index blocks
- [x] Compress index hunks
- [ ] Error if there are already any index blocks present,
      until we're capable of cleanly resuming.

## Bands

- [x] Start/finish a band; make band directory.
- [x] Write some files into a band.
- [x] Add band start and end files.
- [ ] Detect and cope with incomplete bands.
- [x] `list-bands` should show start, end, completeness.

## Make a backup

- [x] Store file body as data blocks
- [x] Walk files or directories in the right order
- [x] Make apaths start with / so we can represent the source root?
- [x] Don't crash on broken symlinks
- [x] Store symlinks as symlinks
- [ ] Store more metadata:
  - [x] Whole-file hash, distinct from the list of blocks
  - [ ] mtime
  - [ ] permissions/owner/group
- [x] Validate names are clean
- [ ] Add tests for unicode names
- [x] Store directory entries
- [ ] Exclusions

## Restore

- [x] restore
- [ ] More unit tests for restore.
- [ ] Create necessary parent directories on restore even if not specifically
      present in backup.
- [ ] cannot overwrite existing directory (unless forced?)

## Split across blocks

- [ ] Store block hash, start, length, as distinct from the file's own hash
- [ ] Insert block-splitting layer

## Robustness

- [ ] Test handling of various broken archives - perhaps needs some scripts
  or infrastructure to construct them
- [ ] decompression failure
- [ ] missing block
- [ ] bad block
- [ ] missing index file
- [ ] File is removed during reading of index

## Testing

- [ ] Test performance of block storage by looking at counts: semi-white-box
  test of side effects
- [x] Migrate from Cram to native Rust tests
  - Is there a Cram-like thing in Rust? Should I write one?
  - <https://www.reddit.com/r/rust/comments/3e6zpq/anyone_doing_functional_tests_for_cli_apps_in_rust/>
- [ ] Filesystem wrapper to allow injecting faults
- [ ] Detection of corrupt block:
  - [ ] Wrong hash
  - [ ] Decompression fails
- [ ] Helper to compare trees and show diff
- [x] Move test fixtures to a subcrate that can be used by blackbox and
      whitebox tests?
- [ ] Helper for blackbox tests: show all output if something fails in the test.
      (Is it enough to just print output unconditionally?)
- [ ] Rename `testsupport` to a seperable `treebuilder`?

## Validate

- [ ] no unexpected files
- [ ] hash of data files is as expected

## Code cleanup

- [x] use `match ... if` not nested `if` to unpack `AlreadyExists` etc
- [x] avoid `Band` holding a reference back to the `Archive`
- [x] Use `ScratchArchive` rather than `scratch_archive`?
- [x] Finish reviewing and integrating `critique` branch
- [x] make `apath` a type rather than methods on a string?

## Resume interrupted backup

- [ ] Detect there's an interrupted band
- [ ] Look at what index blocks are already present
- [ ] Find the last stored name from the last stored index block
- [ ] Maybe check all the data blocks from the last index block
      are actually stored
- [ ] Resume from that filename

## Locking

- [ ] client-side lock to prevent concurrent updates to the same store?
- [ ] Lock file in the archive, maybe in the band header?
      Won't work well on cloud storage.

## Parallelism

All of these need a bounded number of worker threads, and to run a bit ahead
of the task but to still wait for it to complete.

- [ ] Do compression on worker pool.
- [ ] Write out on a background thread

## Security

- [ ] Salt the hashes to avoid DoS collision attacks, and to enable encryption.
  (Store the salt in the base tier? Requires version bump.)
- [ ] Asymmetric encryption?
- [ ] Signing?

## Incremental backups / tiered bands

- [x] Write multiple top-level bands so that you can make more than one backup
  to an archive.
- [ ] Change to the approach in [Rethinking-bands](Rethinking-bands.md),
- [ ] Higher-tier bands
- [ ] Only store blocks not in the parent directory
- [ ] Don't store index entries that are unchanged vs the parent
- [ ] Mark files as deleted if removed since previous tier.

## Cloud storage

- [ ] VFS abstraction
  - Make this a separate Rust package?
- [ ] `conserve replicate` to copy bands from an archive without changing the content?
  - Like an ordering-aware `gsutil rsync` or `rsync`
- [ ] Test on GCS FUSE

## Questionable features

- [ ] Store inode numbers and attempt to restore hard links
- [ ] Store file types other than file/dir/symlink
