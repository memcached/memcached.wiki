## Contents

    - [External storage shim](#external-storage-shim)
    - [Quick Start](#quick-start)
- [Tuning guide](#tuning-guide)
- [Technical breakdown](#technical-breakdown)
- [Rough notes](#rough-notes)
    - [Very high level detail](#very-high-level-detail)
    - [Performance](#performance)
    - [How do I use it?](#how-do-i-use-it)
    - [How safe is this really?](#how-safe-is-this-really)

<!-- end toc -->

## External storage shim

Comprehensive documentation will be filled out over a couple days. If confused, come back in a bit :)

---

Requires memcached 1.5.4 or higher. Requires `./configure --enable-extstore`
during build time.

Feature for extending memcached's memory space onto flash (or similar) storage.

## Quick Start

Extstore is an addition to memcached which leaves the hash table and keys in
memory, but moves values to external storage (usually flash).

### When to use this?

If you only have one or two memcached instances, you probably don't need this.

If stored values are much larger than keys and your hit rate would improve
if you stored data for longer. You may save on cost (RAM can be expensive in
"the cloud") if you have network capacity so spare, or you could improve hit
ratio by storing more data (thus reducing backend cost).

There are useful tools (found via google) for analyzing memcached's stats
output, but you can also simply telnet in and run `stats` and `stats slabs`
and read the output. If you slab classes with large `chunk_size` values also
have a relatively high number of  `total_pages`, and you see evictions, you
can give this a try.

You should also have flash storage. This will not work with rotational media.

### How to use it?

Grab the latest memcached.

Build with: `./configure --enable-extstore && make && make test && sudo make install`

Use your normal startup options (-m -c, etc), and add:

`-o ext_path=/path/to/a/datafile,ext_page_count=100`

Pages have a default size of 64 megabytes, so set this by how much disk
storage you wish to use.

### How to tune it?

Unless your servers are very busy, shouldn't do any further tuning. Try to monitor
the output of `stats` and how much is being written to disk.

If you write too much to memcached, you may write too much to flash, which can
burn out the drive or cause too much latency!

See below for a full description of tuning options.

---

# Tuning guide

`TODO`: Some notes are in the "Rough notes" section below.

---

# Technical breakdown

`TODO`: See the rough notes below for technical notes from the original pull
request.

# Rough notes

See doc/storage.txt for API and some implementation details.
See `memcached -h` for start arguments.
Run `./configure --enable-extstore` to compile the feature in.

Primary features:
 - very high speed. minimal CPU overhead.
 - writes are buffered and flushed sequentially. very good for improving read workload on most devices.
 - keys and headers are left in memory, while data is written to disk. (see below)
 - page compaction for reducing fragmentation over time.
 - multikey reads can be batched to reduce latency from multiple swaps to IO threads.
 - simple. uses a basic thread pool for IO's, suspends/resumes connections.
 - does not block if items are being SET faster than they can be flushed to flash. objects are instead evicted from tail of memory to make space. (reliable, predictable speed)
 - live control of what gets flushed to flash, ie: "objects >= 1024 bytes which are 3600s idle"

Tradeoffs:
 - All data is tracked in memory. A restart of memcached effectively empties flash.
 - Objects leave a small part in memory + the original key. This means very small objects don't get any benefit from being flushed.
 - UDP is not be supported for objects flushed to disk.
 - Not a levelled (or any kind of sophisticated) database. It wants to be fast and forget things, rather than efficiently use 100% of disk space. Expect 80-90% best case.

## Very high level detail

A single file is split into N logical pages of Y size (64M default). Write buffers (8M+) are used to store objects later flushed into pages.

IO threads are used to asynchronously flush write buffers and read items back.

Items are left in the hash table along with their keys, with small (24 byte as of this writing) headers detailing where data lives in flash.

The storage engine recycles pages by changing their version number. Item headers remember both the page ID and version number at the time the object was flushed. An attempted read with the wrong version will result in a miss.

The system is most useful if you have a breakdown of different item sizes: pools with a mix of small and large, or if you can break off a small pool of machines with flash devices to store much larger items. Freeing up more memory on your small item pools can dramatically improve hitrates, or simply reduce costs overall.

## Performance

This is designed for maximum performance. It unifies into the existing hash table data structure in order to avoid burning CPU from shifting items into a secondary system. This also greatly reduces the IOPS required to maintain data.

IE: Rewriting an object does not touch flash. It simply "forgets" the position of the previous item on disk and informs the engine that particular page has fewer bytes stored. The same exists for deletes.

Recycling pages also does not require writing to them.

Compaction however does require rewriting pages. More details of that is in doc/storage.txt

## How do I use it?

`-o ext_path=/data/file,ext_page_count=100` this is enough to get you started. See `memcached --help` for other options. This wiki will update with more details on what the options do, but most users should be able to use a minimal subset of options. If you have a very high performance setup, feel free to reach out and we can walk you through a configuration.

The above creates an external cache of 6.4 gigabytes (100 * 64 meg page size default). Due to how the shim works, you wil not be able to actually store 6.4 gigs due to fragmentation over time. Background jobs will attempt to keep fragmentation in check.

## How safe is this really?

I test pretty aggressively while developing features. The general stability of memcached should attest to a high quality. This feature is still in an experimental tages, but has had a good amount of baking time for the operations it does support. Keep in mind that many features are disabled for items sent to disk (incr/decr/append/prepend)
