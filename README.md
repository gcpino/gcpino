# Guillermo Corpas

Physicist and software engineer working across systems programming,
scientific computing, and machine learning. Based in Spain.

**Stack:** C, C++, Rust, Python / PyTorch, Linux

*Projects below are architected, specified, and verified by me; implemented with AI coding agents.*

## Selected work

### Computational Physics & ML

- [echo-rf](https://github.com/gcpino/echo-rf) — dependency-free C++20 electromagnetic ray-tracing & 2D/3D SAR radar simulator (32B SAH BVH, 42.26 MRays/s, FMCW Range-Doppler, Polarimetric SAR).
- [c-infer](https://github.com/gcpino/c-infer) — dependency-free neural network inference engine in C11 with PyTorch exporter and parity tests.
- [PINN](https://github.com/gcpino/PINN) — physics-informed neural network for the 1D heat equation, validated against the analytical Fourier solution.

### Cryptography & Networking

- [c-xwing](https://github.com/gcpino/c-xwing) — freestanding C11 X-Wing (`ML-KEM-768 + X25519`) hybrid post-quantum KEM, zero allocation, verified against NIST ACVP / IETF KATs and `dudect`.
- [c-esp](https://github.com/gcpino/c-esp) — freestanding zero-allocation IPsec ESP data-plane and RFC 7296 IKEv2 control plane in C11 with `c-xwing` post-quantum key exchange and live strongSwan interop.

### Systems & Storage

- [spsc](https://github.com/gcpino/spsc) — cache-line-aligned lock-free SPSC ring buffer in Rust (498 Mops/s, zero hot-path allocation).
- [balloc](https://github.com/gcpino/balloc) — single-header pre-allocated arena, O(1) pool, and coalescing heap allocators in C.
- [vault](https://github.com/gcpino/vault) — persistent C11 key-value store with WAL, snapshots, and Linux `epoll` TCP server.

Site & technical notes: [gcpino.github.io](https://gcpino.github.io)
