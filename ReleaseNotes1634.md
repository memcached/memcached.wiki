### Memcached 1.6.34 Release Notes

Date: 2024-12-22

### Download

http://www.memcached.org/files/memcached-1.6.34.tar.gz

### Overview

Large improvement for backend memory management, especially when running with
extstore. Can no longer evict random items from memory when moving pages
between slab classes. Numerous fixes, performance improvements, and better
responsiveness to changes in memory have also been done.

The `slab_reassign_evictions_nomem` counter has been removed, since that can
no longer happen. In cases where the page mover needs to evict memory to make
progress, it will evict from the LRU tail instead of random memory.

`extstore_memory_pressure` is a new counter for extstore. In short, extstore
is a system that replaces a "metadata + key + value" in memory with "metadata
+ key + pointer to disk". This counter is a percentage from 0 to 100. When
  100, extstore has no more memory available to turn values into pointers to
disk, and new items will cause evictions from memory.

If you're using memcached as a cache; this is normal behavior. If you are
sensitive to having memory evicted from the cache, this counter will be useful
to monitor.

### Fixes

  * proxy: fix issue with waiting on subreqs

### New Features

None. Changes are refactorings to existing features.

### Contributors

The following people contributed to this release since 1.6.33.

Note that this is based on who contributed changes, not how they were
done.  In many cases, a code snippet on the mailing list or a bug
report ended up as a commit with your name on it.

Note that this is just a summary of how many changes each person made
which doesn't necessarily reflect how significant each change was.
For details on what led up into a branch, either grab the git repo and
look at the output of `git log 1.6.33..1.6.34` or use a web view.

  * Repo list: https://github.com/memcached/memcached/wiki/DevelopmentRepos
  * Web View: http://github.com/memcached/memcached/commits/1.6.34

```
     7	dormando

```
