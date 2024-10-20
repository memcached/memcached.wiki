### Memcached 1.6.32 Release Notes

Date: 2024-10-20

### Download

http://www.memcached.org/files/memcached-1.6.32.tar.gz

### Overview

Bugfix and tuning, mostly for the proxy feature. Several stability fixes were
found while running extreme benchmark testing. Also an important crash fix if
you use anchors with multibyte separators for the router map.

### Fixes

  * core: fix ascii auth bug with missing newlines
  * proxy: tune slot cache freeing algorithm
  * proxy: add missing delete logs to mcp.internal
  * proxy: fix inspector for res with values
  * proxy: fix crash in router code
  * core: fix quoted start arguments
  * core: fix some potential crash with libevent code
  * proxy: fix potential crash under high write load

### New Features

None.

### Contributors

The following people contributed to this release since 1.6.31.

Note that this is based on who contributed changes, not how they were
done.  In many cases, a code snippet on the mailing list or a bug
report ended up as a commit with your name on it.

Note that this is just a summary of how many changes each person made
which doesn't necessarily reflect how significant each change was.
For details on what led up into a branch, either grab the git repo and
look at the output of `git log 1.6.31..1.6.32` or use a web view.

  * Repo list: https://github.com/memcached/memcached/wiki/DevelopmentRepos
  * Web View: http://github.com/memcached/memcached/commits/1.6.32

```
    10	dormando
     1	Finn Frankis
     1	Yufei Hu

```
