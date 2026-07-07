### Memcached 1.6.44 Release Notes

Date: 2026-7-6

### Download

http://www.memcached.org/files/memcached-1.6.44.tar.gz

### Overview

Hot on the heels of the last security release is... another security release.
You know the drill. Hopefully these slow down eventually.

Some issues are boomeranging. If you are validating an area of code, remind
your LLMs to check the same area for unrelated issues. Or, if patching issue A
doesn't cause downstream issue B. Usually I try to do this manually but I
simply have not had the time and it's coming back to bite me.

### Fixes

  * proxy: backends with large values cause overflows
  * ascii: crash with auth enabled and empty newlines
  * crawler: fix potential unlock of unlocked mutex
  * crawler: fix buffer overflow on idle client
  * binprot: allow disabling stats detail


### New Features


### Contributors

The following people contributed to this release since 1.6.43.

Note that this is based on who contributed changes, not how they were
done.  In many cases, a code snippet on the mailing list or a bug
report ended up as a commit with your name on it.

Note that this is just a summary of how many changes each person made
which doesn't necessarily reflect how significant each change was.
For details on what led up into a branch, either grab the git repo and
look at the output of `git log 1.6.43..1.6.44` or use a web view.

  * Repo list: https://github.com/memcached/memcached/wiki/DevelopmentRepos
  * Web View: http://github.com/memcached/memcached/commits/1.6.44

```
     5	dormando

```
