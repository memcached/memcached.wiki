# Memcached Builtin Proxy

- [What is it?](#what-is-it)
- [Quick Start](#quick-start)
- [Status](#status)
- [Commands](#commands)
- [Features](#features)
- [Configuration API](#configuration-api)
    - [API documentation](#api-documentation)
- [Architecture](#architecture)
    - [Request flow](#request-flow)
- [FAQ](#faq)
    - [Why Lua?](#why-lua)
    - [Why not LuaJIT?](#why-not-luajit)
    - [Why not use a mesh router?](#why-not-use-a-mesh-router)
    - [What happens to in-flight requests on config reload?](#what-happens-to-inflight-requests-on-config-reload)

<!-- end toc 4 -->

## What is it?

A proxy speaking the memcached text and meta protocols designed for managing
clusters of memcached servers. It is fast, flexible, and trivial to build and
deploy. Since it is built into memcached and scriptable using Lua (5.4), many
topologies, tricks, and deployment options are possible.

Most existing memcached proxies reflect the architecture of the companies
which originally made them. With the internal proxy, the "route handlers" are
small Lua functions which pass requests into pools of servers. This allows it
to not only emulate most existing proxies, but adapt more closely to your own
architecture as it grows.

## Quick Start

Memcached's builtin proxy is under rapid development. If you are able to, use
the [next branch](https://github.com/memcached/memcached/tree/next)
and build from source. Otherwise, released versions 1.6.21 and higher have a
usable version of the proxy included. Releases are cut from the `next` branch
and should not be more than a month behind.

A configuration flag is necessary to add the code:
```sh
./configure --enable-proxy
make
make test
```

If building from the `next` git branch, you will need to run a script to grab
some vendored code (just Lua, at the moment):
```sh
cd vendor/
./fetch.sh
cd ..
./configure --enable-proxy
make
make test
```

You will need a route library to configure the proxy. Libraries and examples
are here: https://github.com/memcached/memcached-proxylibs - we will use the
`simple` library in this document.

Get a copy of the `lib/simple.lua` file and create a data file like below:

Save this as `example.lua`
```lua
local s = require("simple")

-- by default, sends "/foo/*" to "foo" and "/bar/*" to "bar"
pool{
    name = "foo",
    backends = {"127.0.0.1:11212", "127.0.0.1:11213"},
}

pool{
    name = "bar",
    backends = {"127.0.0.1:11214", "127.0.0.1:11215"},
}
```

You may need to adjust the `require` line to give the full path to where
`simple.lua` was downloaded.

Now, start the proxy:
`memcached -o proxy_config=./example.lua`

You may also specify the path to `simple.lua` via environment variables:
`LUA_PATH="/path/to/simple/?.lua" ./memcached -o proxy_config=./example.lua`

You can route commands to the specified pools by adding "/foo/" or "/bar/" to
the key, ie:

`get /foo/a\r\n` or `get /foo/someotherkey\r\n`

The path is stripped from the key before being sent to the next memcached
daemon.

## Status

At this stage API functions are mostly stable, but are still subject to
occasional change. Most changes in functionality will be either additions or
with a backwards-compatible deprecation cycle.

## Commands

The following commands are relevant for controlling memcached proxy

- `stats proxy`: prints proxy-specific stats counters. Includes dynamically
  created counters from the lua configuration.

- `watch proxyreqs|proxyevents|proxyuser`: watch commands for streaming logs
specific to the proxy.

- Sending a `SIGHUP` signal to memcached will cause the proxy to reload its
  configuration. This does not interrupt active traffic.

## Features

* Supports most of the text and meta protocols
* Dynamically configured pools and route handling
* Pluggable key and distribution hashing algorithms
* Reduces connections to backend servers
* Use of Lua coroutines allows procedural programming style
* Able to selectively override commands, or serve from memcached embedded in
  the proxy
* Design routes to precisely fit your needs via simple Lua
* Flexible topologies: Run as a sidecar client, a large border proxy, or
  directly on an existing pool of servers
* Fast: all performance critical code is still C. Minimal Lua is executed for
  routing requests to backends.

Roadmapped features:
* Expanded API for manipulating request data easily
* TLS support for backend connections (frontend TLS is already supported)
* More peformance and pluggability
* etc.

---

### Example sections and discussion.

---

## Configuration API

To load the configuration, a dedicated thread first compiles the Lua code. It then calls the function `mcp_config_pools`, which loads all backends, collects them into pools, and returns a table holding all of the final pool objects. Next, for each worker thread, they each execute `mcp_config_routes`. This function is expected to set up route handling (code that matches requests to a pool), and sets the command hooks that memcached will call (ie; hooks on get, set, and so on).

The proxy flow starts by parsing a request (ie: `get foo`) and looking for a function hook for this command. If a hook exists, it will call the supplied function. If no hook exists, it will handle the request as though it were a normal memcached.

In lua, this looks like: `mcp.attach(mcp.CMD_GET, function)` - Functions are objects and can be passed as arguments. The function is called within a coroutine, which allows us to designs routes procedurally even if they have to make a network call in the middle of executing.

The function is called with a prototype of:
```lua
function(request)

end
```

The most basic example of a valid route would be:
`mcp.attach(mcp.CMD_GET, function(r) return "SERVER_ERROR no route\r\n" end)`

For any get command, we will return the above string to the client. This isn't very useful as-is. We want to test the key and send the command to a specific backend pool; but the function only takes a request object. How are routes actually built?

The way we recommend configuring routes are with _function closures_. In lua functions can be created capturing the environment they were created in. For example:

```lua
function new_route()
  local res = "SERVER_ERROR no route\r\n"
  return function(r)
    return res
  end
end

mcp.attach(mcp.CMD_GET, new_route())
```

In this example, `new_route()` _returns a function_. This function has access to the environment (`local res = `) of its parent. When proxy calls the `CMD_GET` hook, it's calling the function that was returned by `new_route()`, not `new_route()` itself. This function uselessly returns a string.

This should give you enough context to understand how the libraries in [the proxylibs repository](https://github.com/memcached/memcached-proxylibs) are implemented.

- pools are special functions, when called in the same `function(r) end` format, they match a request to a specific backend server, pause the lua coroutine, executes the command, then resumes the original lua function.
- Backends and pools do not have to be hard coded! Lua can load other lua files, parse data files, or you can make calls to a network service.
- Since routes and pools use the same function prototype, you can route to a route just as easily as you can route to a pool. This lets us _compose_ routes, ie; "check the prefix of the key, then send to the next route, which checks for a command type, then sends to another route that checks a backup server on a miss, which finally sends to a pool".

Since we have a real programming language for both configuration and the routes themselves, we can write loops around patterns and keep the configuration short.

---

### API documentation

Note: most functions have examples and extra documentation in [t/startfile.lua](https://github.com/memcached/memcached/blob/next/t/startfile.lua)

Allowable from `mcp_config_pools` function:

- `mcp.backend(label, hostname|ip, port)`: Creates a backend object. Does
  nothing on its own, must be added to an array and passed to `mcp.pool`. The
`label` argument is to help the proxy uniquely identify a backend object.
`name` is the hostname or IP address of the server, though IP addresses are
strongly recommended as of this writing since DNS lookups can cause
performance issues. `port` is the service port the server is listening on.
  The `label` of a backend gives it a unique cache id. If a backend has the
same label and options during reload, the underlying connections are reused.

- `mcp.backend({ key = "string", key = true, key = 5 })`: An expanded form of describing a backend object. This form allows overriding global settings on a per-backend basis. The
following options are accepted:
  - `label (string)`: Same as the label noted above.
  - `host (string)`: Same as the hostname|ip argument noted above.
  - `port (number)`: Same as above.
  - `tcpkeepalive (boolean)`: Overrides the global `mcp.tcp_keepalive`
  - `failurelimit (count)`: Overrides global `mcp.backend_failure_limit`
  - `connecttimeout (seconds)`: Overrides global `mcp.backend_connect_timeout`
  - `retrywaittime (seconds)`: Overrides global `mcp.backend_retry_waittime`
  - `readtimeout (seconds)`: Overrides global `mcp.backend_read_timeout`
  - `flaptime (seconds)`: Overrides global `mcp.backend_flap_time`
  - `flapbackofframp (seconds)`: Overrides global `mcp.backend_backoff_flap_ramp`
  - `flapbackoffmax (seconds)`: Overrides global `mcp.backend_backoff_flap_max`
  - `connections (count)`: Number of underlying tcp sockets to use.
  - `down (boolean)`: If true, any attempt to access this backend will result
    in immediate failure (`SERVER_ERROR backend failure`)

- `mcp.pool(backend_list, options_table)`: Creates a pool object out of a list
  of objects, configured by an options table. The following options are
accepted:
  - `iothread (boolean, def: true)`: If true, backends listed in this pool use
    a shared thread for IO access, reducing TCP connections. If false, each
memcached worker thread maintains its own backend TCP socket for this pool.
[TODO: add anchor for details]
  - `beprefix (string)`: If supplied this prefix will be added to the lables
    of all specified backends. This means this pool object will get unique TCP
sockets for its backends. Usable for dedicating different sockets for
different purposes (gets vs sets).
  - `seed (string)`: A string to "seed" the hash algorithm for this pool. If
    two pools are created with the same backends, but different seeds, they
will distribute keys differently to the backends.
  - `filter (string)`: See also `filter_conf`. This allows directing sets of
    related keys onto the same backend nodes, improving batch performance.
    - If "stop": Will hash only the first part of a key until the configured
      stop text. IE, a three character string like '|#|'
    - If "tags": Will hash only the parts of a key between two given
      characters. IE, "{}" or "$$"
  - `filter_conf (string)`: Configuration for the requested key hash `filter`
    type.
  - `hash (object)`: Allows overriding the hash algorithm used by the key
    distribution algorithm to map keys onto servers (TODO: docs)
  - `dist (object)`: Allows overriding the key distribution algorithm (TODO:
    docs)
  
- `mcp.add_stat(number, label)`: Creates a fast custom counter, which are
  viewable via the `stats proxy` command. Use a unique constant number for the
`number` argument, and a descriptive text for `label`.
- `mcp.backend_connect_timeout(seconds)`: Time in fractional seconds to wait for a connection before retrying
- `mcp.backend_retry_waittime(seconds)`: Time in whole seconds for waiting
  before attempting to make a new connection after a backend has reached the
  failure limit and been marked bad.
- `mcp.backend_read_timeout(seconds)`: Time in fractional seconds to wait for
  a read response once writing requests to a backend.
- `mcp.backend_failure_limit(seconds)`: Number of times a backend can fail to
  properly connect and validate in a row before being marked as bad.
- `mcp.tcp_keepalive(bool)`: Whether or not all new backends use TCP Keepalive
- `mcp.active_req_limit(count)`: Fast fail if more than this many requests are
  actively being processed at once.
- `mcp.buffer_memory_limit(kilobytes)`: Fast fail if more than roughly this
  many kilobytes are actively in use by requests for request or response value
  buffers.
- `mcp.backend_flap_time(seconds)`: Number of seconds a backend must be held
  open without errors or else it is considered to be flapping. (TODO: docs)
- `mcp.backend_flap_backoff_ramp(seconds)`: A small fractional second value.
  It is multiplied into `retry_waittime` by the number of times it has
  flapped, providing a backoff for how often to retry unhealthy servers.
- `mcp.backend_flap_backoff_max(seconds)`: Maximum number of whole seconds to
  wait before retrying a flapping server. Ensures servers with ephemeral
  issues are occasionally brought back in a reasonable timeframe.

Allowable from `mcp_config_routes` function:

- `mcp.attach(CMD, function)`: Attaches a function to a command hook. See
  [Configuration API](#configuration-api) for details.
- `mcp.request(request, value)`: Takes a string `request` and creates a
  request object from it. This parses the request to ensure it is valid
protocol. Optionally a `value` string can be added to provide the value
portion of a set style request. `value` may also be a response object, the
proxy will internally copy the response value into the new object instead of
needing to copy through lua.
- `mcp.log(message)`: ships text `message` to a log stream viewable via `watch proxyuser`
- `mcp.log_req(request, response, detail)`: Produces detailed log line into
  `watch proxyreqs` stream by comparing the supplied request and response
objects. `detail` is a string that is also passed to the log entry.
- `mcp.log_reqsample(milliseconds, rate, allerrors, request, response,
  detail)`: This function allows conditionally logging detailed request logs,
same as `mcp.log_req`. `request`, `response`, and `detail` are the same.
`milliseconds`, if non-zero, will log all requests which took longer than this
limit to get a result. `rate`, if non-zero, will log an average of "one in
every `rate`" requests, allowing random sampling. `allerrors`, if `true`, will
always generate a log line if an error was generated instead of a typical
response (ie; backend down, malformed request/response, etc).

- `mcp.await(request, pools, limit, mode)`: Takes a `request` object and sends
  it once to each pool in the `pools` argument. With just the request and
pools arguments, `await` will gather all responses/errors for each pool and
return a table of result objects. If the optional `limit` is added, `await`
will return early as soon as `limit` "good" requests are seen. "good" in this
case means a non-error and non-MISS condition. Further `mode` can be
specified, which changes the conditions `limit` is checked against. If `await` returns early, the rest of the requests will still execute in
    the background but their responses will be dropped.
  - `mcp.AWAIT_GOOD`: default mode, non-error and non-miss.
  - `mcp.AWAIT_ANY`: responses of any type (errors, hits, misses, etc). 
  - `mcp.AWAIT_OK`: any non-error, hit or miss. 
  - `mcp.AWAIT_FIRST`: Only returns the response from the first pool in `pools`, regardless of status.
  - `mcp.AWAIT_FASTGOOD`: Return immediately on first HIT, else return after N non-errors.
  - `mcp.AWAIT_BACKGROUND`: Immediately returns an empty table, executes requests fully asynchronously.

- `mcp.stat(number, change)`: Given an index number created from
  `mcp.add_stat`, adds the integer `change` to that counter. `change` may be
positive or negative.

Object methods:

(missing lots of documented methods right now)

request objects:
- `request:key()`: returns the key from the parsed request object
- `request:ltrimkey(number)`: removes number characters from the left side of the key.
- `request:rtrimkey(number)`: removes number characters from the right side of the key.
- `request:ntokens()`: the total number of arguments in the request
- `request:token(n, "token")`: fetches or replaces a token at this position in
  the request. If a blank ("") is passed as the second argument the token is
removed. This can be used, for example, to see or replace the TTL part of a SET
request.
- `request:vlen()`: length in bytes of the value attached to this request
- `request:has_flag('F')`: for use with [[meta|MetaCommands]], a fast function
  for testing if a flag exists in the request string.
- `request:flag_token("F", "Freplacement")`: for use with
  [[meta|MetaCommands]], a fast function for finding and modifying a request
line. Returns `(exists, previous_token)`, a bool on if the flag exists, and if
the flag has a token attached it will be returned in `previous_token`. If a
second argument is passed, it will be used to replace the flag and/or token
argument in the request. A blank ("") value will remove the flag entirely.
NOTE: If you run this command repeatedly on the same token, it will not return
previously updated values. This behavior may change in the future.

response objects:
- `resp:hit()`: whether a request was a successful hit, if that makes sense
  from the original request.
- `resp:ok()`: whether a request was successfully executed to the backend.
  For GET requests, both HIT and MISS are OK.
- `resp:line()`: for use with [[meta|MetaCommands]], returns the full
  response header line.
- `resp:code()`: the response code. Common codes are:
  - `mcp.MCMC_CODE_OK`
  - `mcp.MCMC_CODE_STORED`
  - `mcp.MCMC_CODE_EXISTS`
  - `mcp.MCMC_CODE_MISS`
  -  TODO: document the rest.

---

### Pluggable key hashing

---

### Pluggable key distribution

---

## Architecture

```
+-----------------+
|Client Connection|
+--------+--------+
         |
         |
  +------v--------+
  |               |
  | Accept Thread |
  |               |
  +---+-----------+---+---------------+
      |               |               |
      |               |               |
      |               |               |
   +--v---------+  +--v---------+  +--v---------+
   | Worker     |  | Worker     |  | Worker     |
 +->            |  |            |  |            |
 | | Proxy Lua  |  | Proxy Lua  |  | Proxy Lua  |
 | +------------+  +-----------++  +------+-----+
 |                             |          |
 |                             |          |
 |                             |          |
++-----------------------+    +v----------v--+
|Lua Configuration Thread|    |Backend Thread|
+------------------------+    +--------------+
```

TODO: replace with list of high level components.

Above is a partial architecture of threads in a memcached daemon. The accept and worker threads are the same as a normal instance. When the proxy is enabled, each worker thread gets a dedicated Lua VM for processing route handlers.

A separate Lua configuration thread processes the config file, executes `mcp_config_pools` and creates all of the backend and pool objects. It then copies the configuration to each worker VM. The worker VM's each execute `mcp_config_routes` on load; it is important to keep this function light, though this limitation will be removed in future versions.

As requests are generated from the proxy for backend servers, they are handed off to a dedicated thread which owns the backend TCP sockets. This thread batches requests, executes them, and ships back the responses. There is no Lua VM or any Lua executed on this backend thread. Each backend has a single TCP connection managed by this thread.

Future versions should allow multiple backend threads, with worker threads dedicated to each one. There will also be a mode where each worker thread will manage backend connections itself. In this case there will be as many backend sockets as there are worker threads.

---

### Request Processing

- BG thread
- WIO

---

### Client and backend request batching

---

### Backend connection failure detection

---

### Configuration reload

---

### Backend and Pool object management

---

### Request flow

* A request is received by memcached
* The request is parsed
* If a proxy hook exists for this command, the request is forwarded to the proxy engine, else it is executed like a normal memcached
* A Lua coroutine is created to handle the request, and the top level function assigned to the command hook is called
* This function continues until the request is paired with a pool, at this point the _coroutine is yielded_ and pauses
* Any key hashing and key distribution (ketama, jump, etc) code is executed and the request is matched to a backend server
* The request/backend pair is forwarded to the backend thread for processing
* Once the response is parsed it is shipped back to the original worker thread
* The worker thread _resumes the coroutine_ where it left off
* If the response is return to the top level function, execution stops and the response is sent back to the client

Almost all of the actual processing is done outside of Lua, with Lua used to primarily manage configuration as code.

In the case of `mcp.await` the flow is similar to above, except:
* `mcp.await(r, pools, count, option)` is called against a set of pools, with optional conditions allowing it to return early
* It splits the request into multiple request/backend pairs and forwards all of them to the backend thread for processing
* As the results are returned, they are gathered into a table and optionally checked against early-return conditions (ie; there are 3 pools but we only want the first HIT to be returned)

This is useful for all manner of failover and replication scenarios where parallelism can reduce overall latency.

---

## FAQ

#### Why Lua?

I thought ya'll could use a break from YAML :) We use Lua and its
extensibility like glue: nearly everyone has different methods of managing
their configuration, and in most cases a simple lua script would be able to
parse output from such services or talk to them directly. A handful of for
loops and object reuses can remove tens of thousands of lines of generated
configuration.

For route handling our usage of Lua is more bold, but again it's simply glue.
Configurations for routes will tend to be wide but shallow: just a couple
small function calls based on the contents of the request, and then the
request is handed back off to the C side. Object methods written in C further
avoid copying strings/data to/from Lua for common operations.

Since the proxy integrates with memcached's existing systems, we can (over
time) ensure all large memory allocations are handled outside of Lua. The rest
of the tiny allocations, if any, are tied to a coroutine and released
immediately after the (typically under a millisecond) request/response.

#### Why not LuaJIT?

For half the answer to this, please see [Why lua?](#why-lua) - for loading
configuration the performance difference isn't going to matter much. For route
handling very little work is done from Lua, which will be reduced or removed
as development continues.

When development started LuaJIT had a much more rocky status. Also Lua 5.4 has
a good number of language and performance improvements on its own.

#### Why not use a mesh router?

Memcached's proxy is not intended to replace a mesh router; its scope is much
smaller and more performance focused. A mesh router may be highly confgurable,
with broad support, but will be very slow. Caching services (and in this case
a caching proxy) can be used to restore performance to a service migrated to a
mesh router; for cost or practicality reasons.

Many data queries don't or shouldn't go through a mesh router anyway. If you
want to speed up access to data storage from an application implemented as an
endpoint on a mesh router, a caching service is what sits behind that
endpoint but before its actual data storage.

#### What happens to in-flight requests on config reload?

When the configuration is reloaded, `mcp_config_routes` gets called again.
During this process routes are assembled into functions and `mcp.attach()` is
called with these top level hooks. Any time a request comes in these top level
hooks are checked for their associated function.

This means once a request fires off its hook, it is immune from configuration
changes until it completes. Any new request coming in will see what's
presently configured in a hook and get the new code even as older requests are
being processed.

This does mean you have to be careful with using global variables in Lua: we
suggest the use of function closures for routes to avoid configurations
clashing.
