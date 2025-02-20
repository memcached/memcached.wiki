### Memcached 1.6.37 Release Notes

Date: 2025-2-20

### Download

http://www.memcached.org/files/memcached-1.6.37.tar.gz

### Overview

-X (`--disable-dumping`) now disables `stats detail` as well

Since it's possible to gather information about unrelated keys via
`stats detail dump`, it should be included in the --disable-dumping list.

Credit to Wallarm / https://www.wallarm.com/ for pointing this out.

Since there is _no multitenancy guarantee_ in memcached disabling of
dumps is just for layered protection. Commits to disable the other
dump commands were treated as new features and not security
vulnerabilities in the past... so we will continue to do so.

Out of an abundance of caution we're putting out a notice about this
regardless.

### Fixes

  * proto: -X disables `stats detail` as well

### New Features

None

### Contributors

The following people contributed to this release since 1.6.36.

Note that this is based on who contributed changes, not how they were
done.  In many cases, a code snippet on the mailing list or a bug
report ended up as a commit with your name on it.

Note that this is just a summary of how many changes each person made
which doesn't necessarily reflect how significant each change was.
For details on what led up into a branch, either grab the git repo and
look at the output of `git log 1.6.36..1.6.37` or use a web view.

  * Repo list: https://github.com/memcached/memcached/wiki/DevelopmentRepos
  * Web View: http://github.com/memcached/memcached/commits/1.6.37

```
     3	dormando

```
