### Memcached 1.6.46 Release Notes

Date: 2026-11-28

### Download

http://www.memcached.org/files/memcached-1.6.46.tar.gz

### Overview

Mostly security fixes again.

After 90 days of silence, new ones began trickling in again. I believe these
are all relatively minor compared to the previous release. They require
significant control over the client or network in order to do anything, and
they do not escalate to an RCE (so far as I know).

Thanks to everyone who submitted reports. Please remember to keep them short
and to the point.

### Fixes

  * proto: incr on all-space value leaks old mem
  * proto: close conn on invalid set lengths
  * crawler: fix accidental multiple crawler threads
  * tls: restrict session resumption contexts
  * proto: fix cases where binkeys are unescaped
  * core: restrict protocols more when auth is in use
  * tls: use noref method for peer cert

### New Features

  * proxy: mutator combine step
  * proxy: `rctx:tls_peer_ext(nid)`

### Contributors

The following people contributed to this release since 1.6.45.

Note that this is based on who contributed changes, not how they were
done.  In many cases, a code snippet on the mailing list or a bug
report ended up as a commit with your name on it.

Note that this is just a summary of how many changes each person made
which doesn't necessarily reflect how significant each change was.
For details on what led up into a branch, either grab the git repo and
look at the output of `git log 1.6.45..1.6.46` or use a web view.

  * Repo list: https://github.com/memcached/memcached/wiki/DevelopmentRepos
  * Web View: http://github.com/memcached/memcached/commits/1.6.46

```
    14	dormando

```
