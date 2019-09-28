[toc 2]

# Memcached Text Protocol Meta Commands

NOTE: This is presently an _experimental_ feature. Please experiment with the
feature, but keep an eye on the release notes for significant protocol
changes. After a short period we will stop making incompatible changes and
only create additional flags or commands.

Memcached has additional commands which are used to reduce bytes on the wire,
reduce network roundtrips required for complex queries (such as anti-dogpiling
techniques), expose previously hidden item information, and add many new
features. These are in addition to the existing Text Protocol, and can do
everything the Binary Protocol could do before.

The full description of the Meta commands are available in the Text Protocol
documentation:
 * [Text Protocol](http://github.com/memcached/memcached/blob/master/doc/protocol.txt)

This wiki serves as a companion to protocol.txt with use cases and examples of
the new commands.

## Command Basics

Commands have a basic request/response headers which look like:
```
set request:
 ms foo STF 2 90 1
 hi
response:
 ST STF

get request:
 mg foo stfv

response:
 VA stfv 2 74 1
 hi
 EN

delete request:
 md foo I

response:
 DE I
```

Commands are 2 characters, followed by key, flags, and tokens requested by
flags.
Responses are a 2 character code, with the input flags mirrored, any
additional flags added (for mg), and any requested tokens. Tokens responses
are in the order set by the order of the supplied flags.

For full detail please see [Text
Protocol](http://github.com/memcached/memcached/blob/master/doc/protocol.txt)
documentation.

## Replacing GET/GETS/TOUCH/GAT/GATS

Standard GET:

`mg foo stfv`

GETS (get with CAS):

`mg foo stfcv`

TOUCH (just update TTL, no response data):

`mg foo T 30`

... will update the TTL to be 30 seconds from now.

GAT (get and touch):

`mg foo stfvT 90`

... will fetch standard data and update the TTL to be 90 seconds from now.

GATS (get and touch with CAS):

`mg foo stfcvT 100`

... same as above, but also gets the CAS value for later use.

## New MetaData Flags

`l` flag will show the number of seconds since the item was last
accessed.
`h` flag will return 0 or 1 based on if the item has ever been fetched since
being stored.
`t` flag will return the number of seconds remaining until the item expires
(-1 for infinite)

Others will be documented in protocol.txt

## Atomic Stampeding Herd Handling

We can use the CAS value and some new flags to do stampeding herd (dogpiling)
protection with a minimal number of round trips to the server:

```
request:
 mg foo sfcvN 30
response:
 VA WsfcvN 0 0 6

 EN
```

The `N` flag instructs memcached to automatically create an item on miss, with
a supplied TTL, which is 30 seconds in this example.

In the flags returned a new flag `W` has been added. This is instructing the
client that it has received a miss and has "Won" the right to recache the
item. The client may then directly update the value once it has been fetched
or calculated, or set back using the CAS value it retrieved.

If a different client requests the same item in this time, it will see a slightly
different response:

```
request:
 mg foo sfcvN 30
response:
 VA ZsfcvN 0 0 6

 EN
```

The `Z` flag indicates to the client that a `W` flag has already been sent,
and this is a special non-data item. The client may then retry, wait, or take
a different approach.

This approach was partially achieved in the past by having clients race with
an `add` command after a miss, using special response values, or so on. It is
now collapsed into the normal request/response workflow, and has additional
features.

## Early Recache

The 'R' flag can be used to do an anti-herd early recache of objects nearing
their expiration time. This can be used to reduce misses for frequently
accessed objects. Infrequently accessed objects can be left to expire.

```
request:
 mg foo svtR 30
response:
 VA foo WsvtR 0 29

 EN
```

In this example, the R flag is supplied a token of '30', meaning if the TTL
remaining on an item is less than 30 seconds, attempt to refresh the item.

In the response we see the extra 'W' (win) flag has been returned, signalling
to this client that it should recache the item. Any further clients will
instead see a 'Z' flag, indicating a request has already been sent.

We also see the TTL remaining, via the 't' flag, confirming that the TTL is
below 30 seconds.

The CAS value may also be requested via the 'c' flag, which allows honoring
the recache only if the object hasn't changed since the win token was
received.

```
get request:
 mg foo svcR 30
response:
 VA foo WsvcR 0 999

 EN

set request:
 ms foo SC 3 999
 new\r\n
response:
 ST SC
```

## Serve Stale

Note to self: `ms` with `I` and etc.

Also md command

## Pipelining with Opaque or Key

`O` and `k`

also mn

## Probabilistic Hot Cache

Note to self: `lh`
