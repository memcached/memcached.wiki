### Memcached 1.6.31 Release Notes

Date: 2024-9-7

### Download

http://www.memcached.org/files/memcached-1.6.31.tar.gz

### Overview

Fixes an a critical crash introduced in 1.6.30 when TLS (SSL) is in use.

If a connection is closed before memcached can accept and handshake it, it can
crash due to a null reference.

### Fixes

  * tls: fix logging crash

### New Features

None

### Contributors

The following people contributed to this release since 1.6.30.

Note that this is based on who contributed changes, not how they were
done.  In many cases, a code snippet on the mailing list or a bug
report ended up as a commit with your name on it.

Note that this is just a summary of how many changes each person made
which doesn't necessarily reflect how significant each change was.
For details on what led up into a branch, either grab the git repo and
look at the output of `git log 1.6.30..1.6.31` or use a web view.

  * Repo list: https://github.com/memcached/memcached/wiki/DevelopmentRepos
  * Web View: http://github.com/memcached/memcached/commits/1.6.31

```
     1	dormando

```
