# HTTP Proxy with Caching in C

A forward HTTP proxy written from scratch in C on raw sockets. It accepts client requests, forwards them to the right origin server, and can serve repeat requests from an in-memory cache with a configurable eviction policy.

## How it works

- **Request forwarding:** parses each client request, opens a connection to the origin host, and rewrites the request as an HTTP/1.1 `GET` with the correct `Host` header and `Connection: close`, then relays the response back.
- **Three cache modes, chosen at startup:** `./httpproxy <port> <mode> <n>`
  - pass-through (no cache)
  - **FIFO:** evicts the oldest entry when the cache holds `n` responses
  - **LRU:** a hit moves the entry to the front, and the least recently used entry is evicted
- **Transparent caching:** responses served from the cache carry an injected `Cached: True` header, so tests and clients can tell hits from misses.
- **Strict build:** compiled with `-Wall -Wextra -Werror -pedantic`.

## Testing

Shell test harnesses plus TOML workload files cover pass-through correctness, basic caching, FIFO eviction under stress, cache stress, and multi-host workloads against several backend servers at once.

## Tech

C, POSIX sockets, Make, Bash test harnesses

## Source code

Built as UC Santa Cruz coursework, so the source is kept private to respect course policy. I'm happy to walk through the code with recruiters on request: [LinkedIn](https://www.linkedin.com/in/mohamedsbadri/).
