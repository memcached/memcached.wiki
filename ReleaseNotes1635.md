### Memcached 1.6.35 Release Notes

Date: 2025-2-1

### Download

http://www.memcached.org/files/memcached-1.6.35.tar.gz

### Overview

Potentially significant (5-25%) performance uplift for proxy mode, varying by
workload. Includes refactoring of the background IO subsystem to improve
performance and reliability.

Internal routelib was updated for fixes to existing handlers and new route
handlers were added. Documentation will be updated at:
https://memcached.org/proxy

### Fixes

  * docs: update -I in manpage
  * core: link to proxy docs from help
  * core: improve msg when starting as root without -u
  * core: allow batch submission to IO subsystem
  * proto: allow bare 'get' cmd to autobatch
  * proxy: per-backend automatic logging
  * proxy: speed up coro recycling
  * proxy: internal backend for V2 API
  * proxy: speed up per-worker backend IO
  * core: IO subsystem refactoring

### New Features

Nothing significant.

### Contributors

The following people contributed to this release since 1.6.34.

Note that this is based on who contributed changes, not how they were
done.  In many cases, a code snippet on the mailing list or a bug
report ended up as a commit with your name on it.

Note that this is just a summary of how many changes each person made
which doesn't necessarily reflect how significant each change was.
For details on what led up into a branch, either grab the git repo and
look at the output of `git log 1.6.34..1.6.35` or use a web view.

  * Repo list: https://github.com/memcached/memcached/wiki/DevelopmentRepos
  * Web View: http://github.com/memcached/memcached/commits/1.6.35

```
    12	dormando
     1	Peter (Stig) Edwards

```
