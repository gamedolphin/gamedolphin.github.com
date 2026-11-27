---
title: "Rust all the way down"
taxonomies:
  tags: ["talk"]
path: "/rust-all-the-way-down"
---

<center><a href="/talks/rust-all-the-way-down.html"><img src="/images/rust-all-the-way-down.png"/></a></center>

A talk on pushing the client count of a single realtime relay server at 60Hz: how Rust and its ecosystem help, the crates I found along the way, and the tricks that got it to 5,600 clients on six cores of one machine. A fair amount of `nightly`, `unstable` and `unsafe` ahead.

---

Topics

- Thread per core, busy polling and holding off interrupts
- XDP and AF_XDP, in Rust with `aya` and `xdpilone`
- SIMD for change detection and interest management
- Splitting each tick's work across cores
- Counting allocations in tests

---

[Open the slides](/talks/rust-all-the-way-down.html): click, or use the arrow keys, to step through. The animations run live in the page.
