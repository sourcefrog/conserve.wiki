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

## 2014-04-16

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

The start of this is implemented in sourcefrog/conserve@5784c153dfc38349be0353754f6371f4bc7989e1,
a simple [`BlockWriter`
class](https://github.com/sourcefrog/conserve/blob/5784c153dfc38349be0353754f6371f4bc7989e1/src/block.rs)
that compresses and accumulates the hash of what was written to it.
The question arises here of whether it's OK to buffer compressed
data in memory, and I decided it is: writing blocks to temporary
files will be tedious, and the size we want for good IO should
fit in memory on typical machines.  (Let's say, 1GB or less.)

Next up is to actually write blocks into a block storage directory,
and then we can start writing these into _bands_, the next larger
storage structure.

In writing this I realized the description of versioning semantics
was not so clear and consistent, so I updated that in
sourcefrog/conserve@d09d08c93b39dd7b41613e8e1f8786a440a79f03.
