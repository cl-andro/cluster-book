---
layout: chapter
title: "Chapter 37: Cluster Sandbox Micro-OS, Memory Bounds Safety & Production Stdlib"
permalink: /chapter37/
prev_chapter: /chapter36/
prev_title: "Chapter 36"
---

# Chapter 37: Cluster Sandbox Micro-OS, Memory Bounds Safety & Production Stdlib

Cluster provides isolated bare-metal micro-OS execution via **Cluster Sandbox** (`cl sandbox`), compile-time enabled runtime bounds safety (`--safe-bounds`), asynchronous `epoll` + OpenSSL TLS + parameterized SQLite3 runtime support, and eight new pure-Cluster zero-dependency standard library modules (`std/`).

## 1. Cluster Sandbox (`cl sandbox`)

`cl sandbox` compiles `.cl` source files with `--target x86_64-sandbox` into compact freestanding x86-64 Multiboot ELF images (`14 KB–24 KB` for standard workloads) and boots them in hardware-isolated QEMU instances with fail-closed stubs for host files, sockets, databases, and subprocesses.

```bash
cl sandbox build app.cl --safe-bounds -o app.sandbox.elf
cl sandbox run app.cl --mem 128M --timeout 10
```

## 2. Production Tooling & Stdlib Modules

- `--safe-bounds`: Runtime vector bounds checking (`[cluster] panic: vector index out of bounds`).
- `cl fmt` & `cl lsp`: Code formatting and persistent JSON-RPC 2.0 LSP server with real type-checker diagnostics.
- `std/sysutil.cl`, `std/binpack.cl`, `std/x86_disasm.cl`, `std/gguf.cl`, `std/tfevents.cl`, `std/image.cl`, `std/yaml.cl`, and `std/ndarray.cl`.
