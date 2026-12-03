# Guillermo Corpas

Physicist and software engineer working across systems programming,
scientific computing, and machine learning. Based in Spain.

**Stack:** C, C++, Rust, Python / PyTorch, Linux

## Selected work

- [c-xwing](https://github.com/gcpino/c-xwing) — freestanding C11 X-Wing (`ML-KEM-768 + X25519`) hybrid post-quantum KEM, zero allocation, verified against NIST ACVP / IETF KATs and `dudect`.
- [c-esp](https://github.com/gcpino/c-esp) — zero-allocation Sans-IO IPsec ESP data-plane engine in C11 (ChaCha20-Poly1305, AES-256-GCM, 1024-bit anti-replay, 5-tuple SPD).
- [spsc](https://github.com/gcpino/spsc) — cache-line-aligned lock-free SPSC ring buffer in Rust (498 Mops/s, zero hot-path allocation).
- [c-infer](https://github.com/gcpino/c-infer) — dependency-free neural network inference engine in C11 with PyTorch exporter and parity tests.
- [balloc](https://github.com/gcpino/balloc) — single-header pre-allocated arena, O(1) pool, and coalescing heap allocators in C.
- [vault](https://github.com/gcpino/vault) — persistent C11 key-value store with WAL, snapshots, and Linux `epoll` TCP server.
- [PINN](https://github.com/gcpino/PINN) — physics-informed neural network for the 1D heat equation, validated against the analytical Fourier solution.

Site & technical notes: [gcpino.github.io](https://gcpino.github.io)
