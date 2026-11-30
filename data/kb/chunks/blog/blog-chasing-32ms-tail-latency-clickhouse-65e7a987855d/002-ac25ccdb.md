---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Chasing
topic: chasing-that-32-ms-tail-latency-in-clickhouse-clickhouse
ch_version_introduced: '26.8'
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 9
---

ways to talk to ClickHouse server. The customer's problem involves the Native TCP protocol, so that is our focus. It's important to know a little bit about how the ClickHouse Native protocol works to understand the customer's problem.

The ClickHouse Native protocol is a stateful protocol built on top of the TCP transport protocol. Client and server exchange different protocol messages in different phases (Handshake, INSERT or SELECT). The [official specification for the TCP native protocol](https://clickhouse.com/docs/reference/interfaces/specs/NativeProtocol) describes how it works in detail.

Here is a simplified version of how SELECT queries work at the protocol level.

1. Client sends `Query` (contains SQL, settings, flags, etc).
2. Server streams `Data` packets containing actual result rows.
3. Server also sends intermediate metadata packets (`ProfileEvents`, `Progress`, `Logs`).
4. Server sends `EndOfStream` (EOS) to mark that particular query is complete.
Loading video...What this means for the client is that it has to keep reading from the connection until it receives the `EndOfStream` packet for that particular query, before that query is considered done.

## TCP congestion window 101 \#

TCP is the [well\-known transport\-level protocol](https://datatracker.ietf.org/doc/html/rfc9293), and how it works is out of scope for this article. Here we focus primarily on two characteristics of the TCP protocol that are needed to understand the customer problem precisely.

1. Congestion window
2. TCP\_NODELAY (Nagle's algorithm)

### Congestion window \#

The congestion window (unlike the receiver window) is neither configured on the client side nor on the server side. It's a value that usually starts small (based on `initcwnd`, the initial congestion window value in Linux) and keeps increasing as long as the network between client and server doesn't face any congestion problems (for example, the server can send that number of TCP packets before waiting for an ACK from the client). This is commonly known as [TCP slow start](https://en.wikipedia.org/wiki/TCP_congestion_control#Slow_start).

Basically, TCP limits the amount of unacknowledged data in flight using this congestion window (`cwnd`).

The `initcwnd` value is usually 10 MSS (Maximum Segment Size), but sometimes differs. In the customer's case it was 8 MSS.
