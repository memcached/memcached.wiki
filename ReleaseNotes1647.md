### Memcached 1.6.47 Release Notes

Date: 2026-12-12

### Download

http://www.memcached.org/files/memcached-1.6.47.tar.gz

### Overview

Massive fix release.

Several minor security reports are mixed in here. Lots of user issue and pull
request backlog were audited and merged.

Hard to summarize how many bugs were fixed. A lot of random stability issues,
and a potentially large performance fix for proxy users: Nagle was not
disabled on the backend connection source side, so semi-reliable networks
exhibit poor performance. It was also possible to cause backend connections to
hang if requests came in while it was reconnecting.

We have had an overwhelming number of minor/useless bug reports. Please
consider the triviality and odds of a bug ever being triggered before
reporting it.

### Fixes

  * proxy: fix crash if mutator has empty run
  * auth: close on fail, disallow empty user/pass
  * proxy: fix flaky GC test
  * proxy: Allow backend source IP binding
  * proxy: disable nagle on backend connections
  * core: dont slab reassign if disabled
  * proxy: fix dequeueing of writes during validation
  * proxy: don't exit on config reload failures
  * tls: enable TLS support in memcached-tool
  * core: fix crc32c hw accel on graviton
  * proxy: ensure blank requests have newlines
  * Release memory in function `proxy_init_startfiles`
  * tests: print start command if `T_MEMD_PRINT_CMD` set
  * logger.c: fix overflow in uri encoder
  * logger: avoid missing thread shutdown signal
  * core: reject empty -I
  * proxy: use `tcp_keepalive` setting correctly
  * proxy: avoid connection thread for sub requests
  * util: fix shift overflow in unit-tested scenario
  * proxy: fix building without extstore
  * core: don't crash on shutdown with `no_hashexpand`
  * core: only pause slab threads if they exist
  * proxy: fix stack leak on reload failure
  * udp: Do `conn_release_items` on UDP error
  * tests: remove redundant tests from testapp
  * crawler: tune the reclaim algo slightly
  * proxy: fix req:token(n) fetch returning the key token
  * stats: validate `append_stat` format arguments
  * configure: use a Clang-specific optimization pragma
  * logger: calculate minimal `NEED_ALIGN` padding
  * util: enable format attributes for GCC and Clang
  * proxy: fix off-by-one in null-termination in `mcplib_pool`
  * proto: fixes found from valgrind run
  * tests: make `VALGRIND_TEST=1` work + fix hangs
  * watcher: stay open on half closed connections
  * build: fix autogen.sh deprecation warnings
  * all: 2038 fixes
  * tests: add `make test_2038`
  * proto: segfault on failed set with logs enabled
  * scripts: minor fixes to start-memcached


### New Features

Proxy backends can now bind to source IP with `source = "IP"`

### Contributors

The following people contributed to this release since 1.6.46.

Note that this is based on who contributed changes, not how they were
done.  In many cases, a code snippet on the mailing list or a bug
report ended up as a commit with your name on it.

Note that this is just a summary of how many changes each person made
which doesn't necessarily reflect how significant each change was.
For details on what led up into a branch, either grab the git repo and
look at the output of `git log 1.6.46..1.6.47` or use a web view.

  * Repo list: https://github.com/memcached/memcached/wiki/DevelopmentRepos
  * Web View: http://github.com/memcached/memcached/commits/1.6.47

```
    30	dormando
     2	Bujna, Igor
     2	Yongqiang Tian
     2	yqtian-se
     1	Barry Abrahamson
     1	David Carlier
     1	Dirk Müller
     1	jinyaoguo
     1	sytgj7896321
     1	yeoncheol-kim

```
