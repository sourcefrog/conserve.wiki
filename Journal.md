## Introduction

I decided I'd write a backup program, because I was frustrated with slow
or failed restores from Duplicity, and with other open source solutions.
I love [Rust](rust-lang.org) and thought it'd be good to write a
real application in it.  Also, I learned things both good and bad about storage
formats and performance from bzr, and wanted to try to apply them.

Conserve has been a long time coming, with my earliest notes on an idea for it
dating back to 2011 or earlier. It'll be a while longer before it's ready, as
it only gets a couple of hours a week, not even every week.

My day job has very large systems with complicated requirements and
environments, so it's very refreshing to work on something I entirely understand
and where I can decide the requirements myself.  I do miss simply writing
programs.

I decided to write a journal about development, as a record and to
enhance the reflective process.


## 2016-12-25

:santa: :computer: :christmas_tree:

Progress bar and log messages are now nicely synchronized.  It turns out there's
a bug in either Rust's `term` package or iTerm2 or both, which caused some
screen corruption.  You can optionally see filenames go by with `-v`.

I'd kind of like to show the current filename in the progress bar and not
scroll them all by, as Ninja and Bazel do.  Perhaps that's not the most
important, but:

 - visible performance is sometimes as important as actual
 - transparency is good for debugging
 - knowing what's being backed up is useful

Also, turns out that some of the slow performance I saw on Windows 10 was due to
the Windows Defender anti-virus.  For now, may be easiest to turn that off for
the archive directory, since it's unlikely to find anything interesting.  That
was in part due to the progress UI making it very obvious that machine was
unexpectedly slow.


## 2016-12-17

### Brotli speed

Write speeds were looking rather bad, only about 1-2MB/s on a fast machine.
As an easy step towards that I have turned down Brotli compression from 9 to
4, which still seems to compress well and gives us ~40MB/s.

There's a lot more we can do there including compressing on multiple threads,
which should be reasonably safe and straightforward in Rust, and skipping
uncompressible files.

As it is at the moment though, on my Macbook Pro, tarring the conserve directory
takes 8.2s and a Conserve backup takes 6.51s elapsed, and they are 66MB and 65MB
respectively.  So it's broadly OK.

Though, it still seems pretty slow on a slow ARM machine, with compression at
only about 3MB/s.  [From benchmarks][brotli-speed], gzip might be a better bet
where compression speed matters, as it does here.

[brotli-speed]: https://www.opencpu.org/posts/brotli-benchmarks/

### clap

Other recent changes are switching from `docopt` to `clap` where the
declarations of the options are to my taste a bit easier to maintain and it
gives nice help for subcommands.

### sync

Conserve now always flushes files to disk as they're written.  What I'm trying
to avoid here is, after a crash or sudden power loss, having an index file
that shows that certain files have been backed up, but the data files for them
were lost.

Unless Conserve walks all the data files when resuming, which would
be slow, it won't notice this.  (And really it would have to check their
contents not just that they exist.)

Happily it turns out that `sync` on every file is pretty cheap according to
`conserve --stats`, taking <0.1s even in a whole backup taking many tens
of seconds.  I have not yet tested on Windows or with a magnetic disk though.

### Progress bar and messages

For the terminal UI, we need one object that synchronizes log messages with
the progress bar ([#52]).

[#52]: https://github.com/sourcefrog/conserve/issues/52


## 2016-11-27

Restore now restores symlinks.

I'm thinking perhaps in-process integration tests against the API would be a
good idea. That requires building a library not just a binary, which might
break Clippy.  But Clippy is nice but not critical.

## 2016-11-19

(Rainy day in California.)

I got a progress bar going, showing the count of files and directories stored,
bytes, compression, rate etc.

![Screenshot of progress bar](screenshot/20161119-progress.png)

This also should be unified with the code that writes log messages to the
screen, so they can be synchronized.  Also updates about files saved should be
part of the progress UI probably not log messages, or not just log messages.
Perhaps logging progress counts as a different UI for non-terminal cases.

One thing this makes obvious, and that makes it worth having it, is that
the rate of storing the backup is not all that good for the speed of machine
I'm testing on: maybe this is due to using Brotli and we should try gzip.

## 2016-08-28

(In Maui.)

I split out a `conserve_testsupport` subcrate to avoid copied code between the main
unit tests and the blackbox tests.  This actually feels a bit cleaner than having
them import a `conserve` library, as I previously was, since it limits what
dependencies can exist.

## 2016-08-21

Discovered something nice in `a0b0a76`, which is that `ScratchArchive` can implement
`Deref` and directly act as an `Archive`, while still knowing to clean up after
itself.

Also new today: stats printed nicely, checks that all counters are registered, and
Conserve skips rather than failing on symlinks in the source tree.

## 2016-07-05

(In Philz Redwood City.)

Decided backing up multiple directories into a single archive is complicated
and probably not that useful: the pint is to backup a single tree.  Am pulling
that out.

Did a little update to the man page: is that still the most useful place to
store info? Probably not these days. Probably either html or just built-in
help is better.

`BandId` is now comparable, and archives can now hold more than one band,
which makes them much more useful.  `BandId::next_sibling` makes them nicely
arithmetic.

I tried refactoring `Archive::list_bands` into an iterator, but it makes it
more complicated for no clear benefit, so abandoned this.


## 2016-07-04

Happy birthday, America! 🇺🇸🎆

Lots of recent progress: all small, but moving.

I changed `Band` from holding a reference to the containing `Archive` to just
knowing its own path.  It avoids explicit lifetimes and perhaps is a cleaner
layering anyhow.

Now have index hunks.  Getting close to being able to actually make a backup.
Now to create a band, add some files both to the data blocks and to the index.

I moved the blackbox tests [away from relying on Python Cram](https://github.com/sourcefrog/conserve/commit/ff4cd150dddc3f0f41b3b490324ffafddf1d06db)
to just [running `conserve` as a subprocess from Rust](https://github.com/sourcefrog/conserve/blob/5c3227d8dcaf77d55810e7c90f21c7d6648f0bfd/tests/blackbox.rs).
Seems fine.

Also now have Conserve [storing the data for files](
  https://github.com/sourcefrog/conserve/commit/7f08bdc32e68c24d2315cce02daf7b1498e841d1)
though not yet adding them to the index or anything else that would let them
actually be retrieved.

The `backup.rs` code is [now storing]
(https://github.com/sourcefrog/conserve/blob/054e999b25763029a3c856dfe3eee47a126cbcdf/src/backup.rs)
very approximately what I need, in roughly the right format.  Needs some
clean up to cope with storing multiple files the right way.

Maybe the command should be restricted to `conserve backup ARCHIVE SOURCE`, and
if you want to select things inside that source that can be done with
exclusions. That will make it simpler to get the right ordering.


## 2016-04-26

I tried having a common `Report` trait abstracting whether the report is self-synchronizing or not.
However it doesn't work for an interesting reason: the whole thing about the `SyncReport` is that
it can be updated even through a non-mutable reference, whereas the simple Report needs a mutable
reference.  The trait can't abstract across them.  Java and maybe C++ would gloss over that
by not having such strict concepts of mutability.

Passing a `&mut report` in to the methods does work and seems cleaner, though.

## 2016-04-24

Another fun weekend of development: I added [comparison and sorting of archive internal paths](https://github.com/sourcefrog/conserve/blob/f5342ca76e0fd17ecf21970a4a9f78cd2c8bc598/src/apath.rs).  That feels very elegant in Rust.

There are also now [counters](https://github.com/sourcefrog/conserve/blob/4f3c6d43a435e9eedfac16a13f88704b324d6e77/src/report.rs) of IO, errors, compression, etc.  This brings explicit lifetimes back in to the picture, because [the `BlockDir` holds a reference to a `SyncReport` constructed by the caller](https://github.com/sourcefrog/conserve/blob/45f37fabe744992e5035136eccf0d464a776bb8d/src/block.rs#L96).  I really dislike how this necessitates every function declared in the `impl` to have `&'a` noise, even if it does nothing with `'a`.  But really my unhappiness comes from not knowing whether this is idiomatic Rust or whether there's some simpler way to write it.

**Idea:** Alternatively, just pass a `&mut report` in to every function that will uses it.  Avoids marking lifetime.

I made a [`SyncReport`](https://github.com/sourcefrog/conserve/blob/45f37fabe744992e5035136eccf0d464a776bb8d/src/report.rs#L46) that implicitly locks around each update. It's nice that's possible and it seems like good layering but at the moment with no threads in the picture it seems expensive.  Another option here would be a trait that hides from the receiver whether the `Report` synchronizes or not.

I realized also that the approach of combining small files into blocks is cause a slight complication to writing the index: we don't know the hash in which the file is stored, immediately when it is stored.  We need a pipeline of some number of files that all go into blocks, and then later make their addresses available.

**Next:**

 * refactor counters
 * start adding an index
 * maybe a `conserve cat-block` command?

## 2016-04-16

The contents of backed-up files are stored in compressed, hash-addressed
block files.
(See: [doc/format.md](
https://github.com/sourcefrog/conserve/blob/master/doc/format.md).)

This tries to balance a few considerations:

For cloud data stores we want
files that are not too small (too many round trips) and not too big (too
slow to write.)

I want large files that are changed in place, such as VM images or databases,
to be incrementally updated and not entirely rewritten when they change.
However the rsync rolling-sum approach used in Duplicity is not necessary, and
has a security risk: insertions into files, moving the rest of the data along
is rare for large files.  So Conserve uses a degenerate case of rdiff: it
matches only data with the same strong hash, aligned on a block boundary.

The start of this is implemented in
a simple [`BlockWriter`
class](https://github.com/sourcefrog/conserve/blob/5784c153dfc38349be0353754f6371f4bc7989e1/src/block.rs)
that compresses and accumulates the hash of what was written to it.
The question arises here of whether it's OK to buffer compressed
data in memory, and I decided it is: writing blocks to temporary
files will be tedious, and the size we want for good IO should
fit in memory on typical machines.  (Let's say, 1GB or less.)

In writing this I realized the description of versioning semantics
was not so clear and consistent, so I updated that in
[d09d08c](https://github.com/sourcefrog/conserve/commit/d09d08c93b39dd7b41613e8e1f8786a440a79f03).

Next up is to actually write blocks into a block storage directory,
and then we can start writing these into _bands_, the next larger
storage structure.

One dilemma here is whether to put blocks into subdirectories, or to have one
directory with a potentially very large number of block files.  Choosing at
runtime makes it harder to know where to look for a particular file, and makes
things more complicated.  On most modern filesystems there is no direct limit,
but I would like the option to backup to flash sticks which have a limit in FAT.
I'll use the first three hex chars, for 4096 direct child directories, each of
which can have many files.

Am [trying the Rust Clippy linter](
https://github.com/sourcefrog/conserve/commit/e056a5d7c969bad6d0f99f1b4e53657b50c1d456), but it
[won't work at the moment because this package provides
both a library and binary](
https://github.com/ligthyear/clippy-service/issues/24).

Lifetime management in Rust continues to throw up thought-provoking errors, but
in many cases they are pointing to a real imprecision in the code.
In the case of the `BlockWriter` the object should be consumed as it finishes.
In another language, the object would remain in a state where it can be called,
but should not be.

Storing blocks into a data directory is now done in
[3bf3190](https://github.com/sourcefrog/conserve/commit/3bf31903a07fa3a2de06c98d857a45d0f4fd49bf).
I was going to tell the `BlockWriter` how to store itself, but it turns out
cleaner to have a separate
[`BlockDir`](https://github.com/sourcefrog/conserve/blob/3bf31903a07fa3a2de06c98d857a45d0f4fd49bf/src/block.rs#L80)
which knows about the directory structure and consumes the `BlockWriter`.
Rust lifetimes, again, are awkward at first but create positive design pressure.

[`if let`](https://github.com/sourcefrog/conserve/commit/3bf31903a07fa3a2de06c98d857a45d0f4fd49bf#diff-b1607da6957d03867e9890bd2f395e26R108)
is nice here for error handling: if `create_dir` returns an error and the error is not
`AlreadyExists`, return it.

I started using a type alias, [`type BlockHash = String`](https://github.com/sourcefrog/conserve/commit/02021976eb312f73ec6174925d2512e86c88ebcc)
to be more descriptive in the API. It's interchangeable with a regular `String`.
