<div align="center">

# Awesome Blood [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated index of apps, libraries, tools and resources for the [Blood programming language](https://github.com/anomalyco/blood) — a fast, memory-safe systems language that compiles to native code and WebAssembly.

[Official](https://github.com/anomalyco/blood) · [Website](https://blood-lang.org) · [Guide](https://github.com/anomalyco/blood/tree/dev/docs/guide) · [Packages on HOL](https://hol.org/blood-lang?kind=package) · [Contributing](#contributing)

</div>

> [!WARNING]
> **Blood is early pre-alpha and changes quickly, with no backward compatibility before 1.0.** The ownership checker has known gaps, and its cryptography and TLS are unaudited. Do not use them in production.

> [!NOTE]
> This is a community-curated list, not affiliated with or endorsed by Anomaly. Blood's ecosystem moves fast — see the [HOL Blood registry](https://hol.org/blood-lang?kind=package) for a live directory with nightly source scans.

## Contents

- [Official](#official)
- [Learning & References](#learning--references)
- [Editor Support](#editor-support)
- [First-Party Packages](#first-party-packages)
  - [Packages: Data formats](#packages-data-formats)
  - [Packages: Compression and archives](#packages-compression-and-archives)
  - [Packages: Databases](#packages-databases)
  - [Packages: Networking](#packages-networking)
  - [Packages: Text and search](#packages-text-and-search)
  - [Packages: Collections and numbers](#packages-collections-and-numbers)
  - [Packages: Cryptography](#packages-cryptography)
  - [Packages: Interfaces](#packages-interfaces)
  - [Packages: Graphics, audio and time](#packages-graphics-audio-and-time)
  - [Packages: Systems and testing](#packages-systems-and-testing)
- [Community Libraries](#community-libraries)
  - [Libraries: Data, storage and search](#libraries-data-storage-and-search)
  - [Libraries: Text, documents and parsing](#libraries-text-documents-and-parsing)
  - [Libraries: Web, networking and APIs](#libraries-web-networking-and-apis)
  - [Libraries: UI, graphics and media](#libraries-ui-graphics-and-media)
  - [Libraries: Language runtimes, AI and agents](#libraries-language-runtimes-ai-and-agents)
- [Applications](#applications)
  - [Apps: Command line](#apps-command-line)
  - [Apps: Developer tools](#apps-developer-tools)
  - [Apps: Desktop and productivity](#apps-desktop-and-productivity)
  - [Apps: Media and creative](#apps-media-and-creative)
- [Games & Demos](#games--demos)
- [Tooling & Ecosystem](#tooling--ecosystem)
  - [Tooling: Registries and directories](#tooling-registries-and-directories)
  - [Tooling: Build and packaging](#tooling-build-and-packaging)
  - [Tooling: Compatibility, linting and testing](#tooling-compatibility-linting-and-testing)
  - [Tooling: Compilers and interpreters](#tooling-compilers-and-interpreters)
  - [Tooling: Other awesome lists](#tooling-other-awesome-lists)
- [Articles & Media](#articles--media)
- [Community](#community)
- [Contributing](#contributing)
- [License](#license)

## Official

- [Apps](https://github.com/anomalyco/blood/tree/dev/apps) - Official command-line tools written in Blood, including `bawk`, `bdu`, `bfd`, `bgrep`, `bjq`, `bbat`, `bcsv`, `bdiff`, `bmd`, `bsed` and `bsqlite`.
- [Benchmarks](https://github.com/anomalyco/blood-benchmarks) - Reproducible benchmarks against Rust, C, C++, Go, Zig and Rattle, including the losses.
- [Blood](https://github.com/anomalyco/blood) - The official repository: self-hosting compiler, standard library, first-party packages, apps and issue tracker.
- [Blood guide](https://github.com/anomalyco/blood/tree/dev/docs/guide) - Official guide to the language, effects, ownership, concurrency, testing, packages and performance.
- [Blood website](https://blood-lang.org) - Language overview, installation, checked examples and the official command-line tools.
- [Coding-agent skill](https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md) - Official instructions and checked examples that teach coding agents to write Blood.
- [Editor support](https://github.com/anomalyco/blood/tree/dev/editors) - Official syntax grammars and editor integrations.
- [Examples](https://github.com/anomalyco/blood/tree/dev/examples) - Official starter programs, smallest first, plus larger standalone examples.
- [llms.txt](https://blood-lang.org/llms.txt) - Every public Blood page as Markdown for coding agents, with `llms-full.txt` combining them.
- [Package index](https://github.com/anomalyco/blood/tree/dev/pkg) - Official first-party packages for UI, databases, networking, data formats, compression, media, math, testing and systems.
- [Releases](https://github.com/anomalyco/blood/releases) - Prebuilt toolchains, checksums and release notes.
- [Security policy](https://github.com/anomalyco/blood/blob/dev/.github/SECURITY.md) - Vulnerability-reporting process and the boundaries of Blood's safety guarantees.
- [Standard library](https://github.com/anomalyco/blood/tree/dev/std) - Core standard library source and layout.

## Learning & References

- [Blood by Example](https://github.com/Auhely/blood-by-example) - Runnable examples, tests and exercises in English and Spanish.
- [Blood samples](https://github.com/closetheloop-dev/blood-samples) - Sample programs for TypeScript and Rust developers.
- [Blood Seekho](https://github.com/TheAakashSingh/blood-seekho) - Learn the Blood programming language in Hindi.

## Editor Support

- [Blood LSP](https://github.com/anomalyco/blood/blob/dev/docs/compiler-workflow.md) - Built-in language server run with `blood lsp`.
- [Neovim plugin](https://github.com/anomalyco/blood/tree/dev/editors/nvim) - Highlighting, folds, indentation, comment toggling and `blood lsp` setup.
- [Sublime Text grammar](https://github.com/anomalyco/blood/tree/dev/editors/sublime) - Sublime Text syntax highlighting for `.blood` files.
- [Tree-sitter grammar](https://github.com/anomalyco/blood/tree/dev/editors/tree-sitter) - Authoring grammar, external scanner and queries; generated parser at [anomalyco/tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood).
- [VS Code / TextMate extension](https://github.com/anomalyco/blood/tree/dev/editors/textmate) - Highlighting, bracket and comment rules for VS Code, Cursor, Windsurf, VSCodium and other TextMate-compatible editors.
- [Zed extension](https://github.com/anomalyco/blood/tree/dev/editors/zed) - Syntax highlighting, auto-closing, indentation and outline support.

## First-Party Packages

All packages ship with the Blood repository and are installed with `blood pkg add <name>`. Packages marked *(early)* have had the least testing and are expected to change.

### Packages: Data formats

- [`arrow`](https://github.com/anomalyco/blood/tree/dev/pkg/arrow) *(early)* - Apache Arrow arrays, record batches, compute kernels and IPC files.
- [`cbor`](https://github.com/anomalyco/blood/tree/dev/pkg/cbor) *(early)* - CBOR encoding and decoding.
- [`config`](https://github.com/anomalyco/blood/tree/dev/pkg/config) - Settings merged from `.env` and TOML, with secrets kept out of errors.
- [`csv`](https://github.com/anomalyco/blood/tree/dev/pkg/csv) - CSV and TSV reading and writing.
- [`gguf`](https://github.com/anomalyco/blood/tree/dev/pkg/gguf) *(early)* - GGUF model headers, metadata and tensor tables.
- [`html`](https://github.com/anomalyco/blood/tree/dev/pkg/html) *(early)* - HTML entities and escaping.
- [`md`](https://github.com/anomalyco/blood/tree/dev/pkg/md) - Markdown and GFM to HTML or terminal text.
- [`mermaid`](https://github.com/anomalyco/blood/tree/dev/pkg/mermaid) - Mermaid diagrams, laid out and exported as SVG.
- [`msgpack`](https://github.com/anomalyco/blood/tree/dev/pkg/msgpack) *(early)* - MessagePack encoding and decoding.
- [`parquet`](https://github.com/anomalyco/blood/tree/dev/pkg/parquet) *(early)* - Reads Apache Parquet files.
- [`pdf`](https://github.com/anomalyco/blood/tree/dev/pkg/pdf) - Reads, splits and merges PDFs, and extracts raw text.
- [`proto`](https://github.com/anomalyco/blood/tree/dev/pkg/proto) - Protobuf encoding and decoding.
- [`proto.gen`](https://github.com/anomalyco/blood/tree/dev/pkg/proto/gen) - Pure-Blood proto3 schema parsing, validation and deterministic code generation.
- [`semver`](https://github.com/anomalyco/blood/tree/dev/pkg/semver) *(early)* - Semantic versions and version requirements.
- [`toml`](https://github.com/anomalyco/blood/tree/dev/pkg/toml) - Parses, edits and formats TOML while keeping comments.
- [`xml`](https://github.com/anomalyco/blood/tree/dev/pkg/xml) - Scans XML 1.0 a chunk at a time.
- [`yaml`](https://github.com/anomalyco/blood/tree/dev/pkg/yaml) *(early)* - Parses and writes YAML 1.2.2.

### Packages: Compression and archives

- [`brotli`](https://github.com/anomalyco/blood/tree/dev/pkg/brotli) - Decodes Brotli.
- [`lz4`](https://github.com/anomalyco/blood/tree/dev/pkg/lz4) *(early)* - LZ4 blocks and frames.
- [`snappy`](https://github.com/anomalyco/blood/tree/dev/pkg/snappy) *(early)* - Snappy blocks and frames.
- [`tar`](https://github.com/anomalyco/blood/tree/dev/pkg/tar) - Tar archives (USTAR, PAX and GNU).
- [`xz`](https://github.com/anomalyco/blood/tree/dev/pkg/xz) *(early)* - XZ and LZMA2.
- [`zip`](https://github.com/anomalyco/blood/tree/dev/pkg/zip) - ZIP archives.
- Gzip, Deflate and Zstandard live in [`std.compress`](https://github.com/anomalyco/blood/tree/dev/std/compress).

### Packages: Databases

- [`bsqlite`](https://github.com/anomalyco/blood/tree/dev/pkg/bsqlite) - Reads and writes SQLite 3 files, also from C and WebAssembly via `bsqlite.cabi`.
- [`kv`](https://github.com/anomalyco/blood/tree/dev/pkg/kv) - An embedded key-value store.
- [`pg`](https://github.com/anomalyco/blood/tree/dev/pkg/pg) - A PostgreSQL client.
- [`redis`](https://github.com/anomalyco/blood/tree/dev/pkg/redis) *(early)* - A Redis client.
- [`sql`](https://github.com/anomalyco/blood/tree/dev/pkg/sql) - One interface for SQL databases, with `sql.sqlite` on `bsqlite` and `sql.pg` on `pg`.

### Packages: Networking

- [`grpc`](https://github.com/anomalyco/blood/tree/dev/pkg/grpc) - gRPC clients and servers.
- [`http`](https://github.com/anomalyco/blood/tree/dev/pkg/http) - HTTP/1.1 and HTTP/2 clients and servers, routing, SSE and WebSockets.
- [`http.h3`](https://github.com/anomalyco/blood/tree/dev/pkg/http/h3) *(early)* - HTTP/3 over `quic`.
- [`http.tls`](https://github.com/anomalyco/blood/tree/dev/pkg/http/tls) - HTTPS for `http` clients.
- [`jsonrpc`](https://github.com/anomalyco/blood/tree/dev/pkg/jsonrpc) *(early)* - JSON-RPC 2.0 messages, clients and servers.
- [`jwt`](https://github.com/anomalyco/blood/tree/dev/pkg/jwt) *(early)* - Signs and verifies JSON Web Tokens.
- [`mcp`](https://github.com/anomalyco/blood/tree/dev/pkg/mcp) *(early)* - MCP server and `mcp.stdio` transport.
- [`quic`](https://github.com/anomalyco/blood/tree/dev/pkg/quic) *(early)* - QUIC through ngtcp2 and OpenSSL.
- [`tls`](https://github.com/anomalyco/blood/tree/dev/pkg/tls) - TLS 1.3 and certificate checks; only `tls.io` uses sockets.

### Packages: Text and search

- [`ansi`](https://github.com/anomalyco/blood/tree/dev/pkg/ansi) - Finds terminal control sequences in text.
- [`diff`](https://github.com/anomalyco/blood/tree/dev/pkg/diff) - Diffs, patches and three-way merges.
- [`fuzzy`](https://github.com/anomalyco/blood/tree/dev/pkg/fuzzy) - Scored fuzzy matching for pickers.
- [`grammar`](https://github.com/anomalyco/blood/tree/dev/pkg/grammar) - Constrains model output to a JSON Schema, regex or EBNF grammar.
- [`regex`](https://github.com/anomalyco/blood/tree/dev/pkg/regex) - Regular expressions.
- [`syntax`](https://github.com/anomalyco/blood/tree/dev/pkg/syntax) - A fast lexer for highlighting ten languages.
- [`tree_sitter`](https://github.com/anomalyco/blood/tree/dev/pkg/tree_sitter) - Runs Tree-sitter grammars, with incremental edits.

### Packages: Collections and numbers

- [`bitmap`](https://github.com/anomalyco/blood/tree/dev/pkg/bitmap) *(early)* - Dense and Roaring bitmaps.
- [`blas`](https://github.com/anomalyco/blood/tree/dev/pkg/blas) *(early)* - Vector and matrix routines, in Blood or on Accelerate and OpenBLAS via `blas.cblas`.
- [`cache`](https://github.com/anomalyco/blood/tree/dev/pkg/cache) *(early)* - Bounded caches with LRU or TinyLFU eviction and expiry.
- [`decimal`](https://github.com/anomalyco/blood/tree/dev/pkg/decimal) *(early)* - Exact decimal arithmetic for money.
- [`graph`](https://github.com/anomalyco/blood/tree/dev/pkg/graph) *(early)* - Graphs, traversals and shortest paths.
- [`kmeans`](https://github.com/anomalyco/blood/tree/dev/pkg/kmeans) - k-means clustering.
- [`math`](https://github.com/anomalyco/blood/tree/dev/pkg/math) - 2D and 3D vectors, matrices and quaternions.
- [`math.tex`](https://github.com/anomalyco/blood/tree/dev/pkg/math/tex) - Parses and lays out LaTeX math.
- [`pool`](https://github.com/anomalyco/blood/tree/dev/pkg/pool) - Bounded pools for connections and other resources.
- [`ratelimit`](https://github.com/anomalyco/blood/tree/dev/pkg/ratelimit) *(early)* - Token-bucket rate limits.
- [`rational`](https://github.com/anomalyco/blood/tree/dev/pkg/rational) *(early)* - Exact fractions.
- [`schedule`](https://github.com/anomalyco/blood/tree/dev/pkg/schedule) - Retry and repeat schedules with jitter.
- [`sketch`](https://github.com/anomalyco/blood/tree/dev/pkg/sketch) *(early)* - Bloom and cuckoo filters, HyperLogLog, Count-Min and KLL.
- [`trie`](https://github.com/anomalyco/blood/tree/dev/pkg/trie) *(early)* - Radix tries and IP routing tables.
- [`uint`](https://github.com/anomalyco/blood/tree/dev/pkg/uint) *(early)* - 128, 256 and 512-bit unsigned integers.

### Packages: Cryptography

> [!CAUTION]
> Cryptography and TLS are unaudited and not for production use.

- [`bls`](https://github.com/anomalyco/blood/tree/dev/pkg/bls) *(early)* - BLS12-381 signatures through the native `blst` library.
- [`kzg`](https://github.com/anomalyco/blood/tree/dev/pkg/kzg) *(early)* - KZG polynomial commitments through `blst`.
- [`merkle`](https://github.com/anomalyco/blood/tree/dev/pkg/merkle) *(early)* - Merkle trees and inclusion proofs.
- [`secp256k1`](https://github.com/anomalyco/blood/tree/dev/pkg/secp256k1) *(early)* - ECDSA verification and key recovery through `libsecp256k1`.

### Packages: Interfaces

- [`pty`](https://github.com/anomalyco/blood/tree/dev/pkg/pty) - Starts programs in a pseudo-terminal.
- [`terminal`](https://github.com/anomalyco/blood/tree/dev/pkg/terminal) - Terminal screens, input decoding and drawing, under `tui`.
- [`tui`](https://github.com/anomalyco/blood/tree/dev/pkg/tui) - Full-screen and inline terminal apps.
- [`ui`](https://github.com/anomalyco/blood/tree/dev/pkg/ui) - Native windows on macOS, Linux and Windows, plus iOS, Android and the web; includes `ui.app`, `ui.desktop`, `ui.terminal`, `ui.android`, `ui.web`, `ui.inbox` and `ui.doc`.
- [`vt`](https://github.com/anomalyco/blood/tree/dev/pkg/vt) - A terminal emulator without a window.

### Packages: Graphics, audio and time

- [`audio`](https://github.com/anomalyco/blood/tree/dev/pkg/audio) - Sound synthesis and scores, with ready-made effects in `audio.sfx`.
- [`color`](https://github.com/anomalyco/blood/tree/dev/pkg/color) - Color spaces, corrections and `.cube` LUTs.
- [`ffv1`](https://github.com/anomalyco/blood/tree/dev/pkg/ffv1) *(early)* - Reads and writes FFV1 lossless video frames.
- [`flac`](https://github.com/anomalyco/blood/tree/dev/pkg/flac) *(early)* - Reads and writes FLAC audio.
- [`gpu`](https://github.com/anomalyco/blood/tree/dev/pkg/gpu) - Building blocks for GPU hosts, with a simulator for tests.
- [`image`](https://github.com/anomalyco/blood/tree/dev/pkg/image) - Decodes, resizes and encodes images, also from C and WebAssembly via `image.cabi`.
- [`materials`](https://github.com/anomalyco/blood/tree/dev/pkg/materials) - Twenty OpenPBR materials and procedural surfaces.
- [`motion`](https://github.com/anomalyco/blood/tree/dev/pkg/motion) - Springs, easing curves and sequences.
- [`noise`](https://github.com/anomalyco/blood/tree/dev/pkg/noise) - Seeded procedural noise.
- [`shader`](https://github.com/anomalyco/blood/tree/dev/pkg/shader) - WGSL fragment shaders that also run on the CPU.
- [`svg`](https://github.com/anomalyco/blood/tree/dev/pkg/svg) - Parses SVG and draws it on the CPU.
- [`time`](https://github.com/anomalyco/blood/tree/dev/pkg/time) - Time zones.
- [`timeline`](https://github.com/anomalyco/blood/tree/dev/pkg/timeline) - Frame and shutter timing for video.

### Packages: Systems and testing

- [`abi`](https://github.com/anomalyco/blood/tree/dev/pkg/abi) - C, Metal, WGSL and HLSL headers from Blood structs.
- [`binfmt`](https://github.com/anomalyco/blood/tree/dev/pkg/binfmt) - ELF, Mach-O, PE, archives and DWARF line tables.
- [`blood_core`](https://github.com/anomalyco/blood/tree/dev/pkg/core) - Shared types for assets, snapshots and caches.
- [`git`](https://github.com/anomalyco/blood/tree/dev/pkg/git) *(early)* - Reads a local Git repository: index, objects, refs, history, diffs and status.
- [`jni`](https://github.com/anomalyco/blood/tree/dev/pkg/jni) *(early)* - Java Native Interface bindings.
- [`log`](https://github.com/anomalyco/blood/tree/dev/pkg/log) - Where `std.Log` output goes: stderr, files or memory; `log.otlp` sends logs to an OpenTelemetry collector.
- [`lua`](https://github.com/anomalyco/blood/tree/dev/pkg/lua) *(early)* - Sandboxed Lua 5.1 interpreter.
- [`metrics`](https://github.com/anomalyco/blood/tree/dev/pkg/metrics) *(early)* - Prometheus counters, gauges and histograms.
- [`objc`](https://github.com/anomalyco/blood/tree/dev/pkg/objc) - Objective-C interop.
- [`otel`](https://github.com/anomalyco/blood/tree/dev/pkg/otel) *(early)* - OpenTelemetry tracing.
- [`verify`](https://github.com/anomalyco/blood/tree/dev/pkg/verify) - Property tests, model checking and simulation.
- [`walk`](https://github.com/anomalyco/blood/tree/dev/pkg/walk) - Walks directories following `.gitignore`.
- [`watch`](https://github.com/anomalyco/blood/tree/dev/pkg/watch) - Watches a directory tree for changes, also from C via `watch.cabi`.

## Community Libraries

- [Kardio](https://github.com/dzmitrys-dev/kardio) **(WIP)** - Work-in-progress full-stack web framework for Blood built around explicit `needs`/`fails` effects, migrations, queues and an agent-friendly JSON CLI.
- [linq-blood-lang](https://github.com/dzmitrys-dev/linq-blood-lang) **(WIP)** - Work-in-progress LINQ-style query library for Blood.

### Libraries: Data, storage and search

- [blood-actor](https://github.com/logres-io/blood-actor) - Durable actors stored in SQLite or PostgreSQL that handle one message at a time and persist state, messages and timers together.
- [blood-bm25](https://github.com/adonm/blood-bm25) - BM25 full-text search index with Roaring bitmap postings, positional phrase and slop queries, prefix and fuzzy matching, and Zstd persistence.
- [blood-chargewire](https://github.com/adonm/blood-chargewire) - Pure-Blood Chargewire 1.0 HTTP/Arrow IPC SQL and ADBC server protocol library.
- [blood-geo](https://github.com/adonm/blood-geo) - Geospatial geometry, WKB/WKT/GeoJSON, STR R-tree, CRS/PROJ transforms, H3 indexing and Mapbox Vector Tiles.
- [blood-geoio](https://github.com/adonm/blood-geoio) - Geospatial format I/O for GeoJSON, FlatGeobuf, GeoPackage, Shapefile, KML/GPX, GeoTIFF/COG and GeoParquet metadata.
- [blood-gltf](https://github.com/yusakman/blood-gltf) - Pure-Blood glTF 2.0 and GLB reader that parses documents, binary chunks and accessors into a renderable vertex stream.
- [blood-hnsw](https://github.com/adonm/blood-hnsw) - SIMD and SQ8 vector similarity kernels with a flat-arena HNSW index, zero-allocation search and Zstd persistence.
- [blood-pmtiles](https://github.com/adonm/blood-pmtiles) - PMTiles v3 and MBTiles cloud-native map tile archive reader and writer.
- [blood-quack-wire](https://github.com/adonm/blood-quack-wire) - Pure-Blood DuckDB Quack v3 binary wire protocol codec with zero dependencies.
- [blood-raft](https://github.com/logres-io/blood-raft) - Raft consensus with elections, snapshots and a crash-safe file store; the core performs no I/O.
- [blood-s3fifo](https://github.com/adonm/blood-s3fifo) - Sixteen-shard S3-FIFO scan-resistant block cache, range coalescer, singleflight dedup and ObjectStore VFS.
- [blood-xlsx](https://github.com/adonm/blood-xlsx) - Pure-Blood Excel `.xlsx` spreadsheet reader and writer.
- [bloodbORM](https://github.com/pabloprx/bloodborm) - Experimental SQLite schema migrations generated from Blood structs, as a library and command-line tool.
- [BloodDB](https://github.com/0xkernveil/BloodDB) - Git for local data and AI agent memory: single-file versioned database with branches, three-way merge, SIMD vector search and WASM.
- [bpe](https://github.com/superintelligenceco/bpe) - Pure-Blood tiktoken-compatible BPE tokenizer for `cl100k_base`, `o200k_base` and `r50k_base`, with parallel batch encoding and vocabulary training.
- [bson.blood](https://github.com/infinitytmbots/bson.blood) - MongoDB's BSON and Extended JSON, with mapping to your own structs and strict limits for untrusted input.
- [hnsw](https://github.com/superintelligenceco/hnsw) - SIMD-accelerated HNSW approximate nearest-neighbour index with quantisation, flat arenas and binary serialization.
- [mongo.blood](https://github.com/infinitytmbots/mongo.blood) - An early MongoDB client in pure Blood with transactions, change streams, connection pooling and replica-set failover.
- [Spatter](https://github.com/rvcas/spatter) - Drizzle-like typed SQL query builder and schema toolkit for PostgreSQL, MySQL and SQLite over Blood's `sql` service.
- [Strata](https://github.com/OneNoted/blood-strata) - Power-cut tolerant NOR flash journal for sensor readings, with a small file store.
- [trabecule](https://github.com/elcoosp/trabecule) - Approximate nearest-neighbour index in pure Blood: HNSW over BLAS distances with graph invariants proved using `pkg/verify`.
- [uuid](https://github.com/superintelligenceco/uuid) - Zero-allocation RFC 9562 UUID (v4, v5, v7 with monotonic counter), ULID and NanoID library with explicit `Clock`/`Random` capabilities.

### Libraries: Text, documents and parsing

- [blood-brotli](https://github.com/arch-fan/blood-brotli) - Brotli encoder with levels 0 to 11, streams and dictionaries, also buildable as a C library.
- [blood-css](https://github.com/adonm/blood-css) - CSS3 and Cascade Level 5 parser, selector matcher and Bloom-filtered rule index.
- [blood-font-raster](https://github.com/adonm/blood-font-raster) - Anti-aliased Bezier glyph rasterizer with glyph and shaped-run caches.
- [blood-html](https://github.com/adonm/blood-html) - WHATWG HTML5 tokenizer, tree builder, DOM arena and jsoup-style text and tag extraction.
- [blood-inet](https://github.com/adonm/blood-inet) - Pure-Blood IPv4 and IPv6 CIDR parsing, RFC 5952 formatting, containment and subnet math.
- [blood-qr](https://github.com/adonm/blood-qr) - Pure-Blood ISO/IEC 18004 QR code encoder and UTF-8 half-block terminal renderer.
- [blood-woff](https://github.com/adonm/blood-woff) - Pure-Blood WOFF 1.0 and WOFF 2.0 web font decoder to SFNT/OpenType.
- [bsoup](https://github.com/dallas-ng/bsoup) - A port of Python's Beautiful Soup that parses, searches, edits and prints broken HTML and XML such as RSS and Atom feeds.
- [html-sanitizer.blood](https://github.com/distortriver/html-sanitizer.blood) - Cleans untrusted HTML against an allowlist to prevent XSS, with policies for comments and rendered Markdown.
- [humanize](https://github.com/infinitytmbots/humanize.blood) - Formats and parses human-readable numbers, byte sizes, durations and relative times.
- [libphonenumber.blood](https://github.com/distortriver/libphonenumber.blood) - Port of Google's libphonenumber for parsing, validating and formatting phone numbers of every country.
- [parla](https://github.com/parlajs/parla-blood) - Experimental typed i18n where a macro reads ICU or MessageFormat 2 messages at compile time, with plurals and number grouping per locale.
- [uap-blood](https://github.com/Siemko/uap-blood) - Browser, operating system and device detection from user-agent strings, ported from uap-go.
- [wikilink](https://github.com/raythurman2386/blood-wikilink) - Obsidian-style wikilink, heading and block-reference parsing for Markdown in pure Blood.

### Libraries: Web, networking and APIs

- [Bento for Blood](https://github.com/bentonow/bento-blood) - Experimental SDK for the Bento email API: send mail, manage subscribers and track events.
- [Blood AWS SDK](https://github.com/guizmaii-opensource/blood-aws) - Unofficial AWS SDK for Blood, with a client for every AWS service generated from AWS's Smithy models on the AWS Common Runtime.
- [blood-aws](https://github.com/adonm/blood-aws) - Pure-Blood AWS SigV4 request signer and presigned URL generator, typed S3 request and XML codecs, and S3 Tables helpers.
- [blood-datastar](https://github.com/logres-io/blood-datastar) - Unofficial Datastar package that updates pages with HTML and signals over Blood's own HTTP server.
- [blood-dotenv](https://github.com/oieduardorabelo/blood-dotenv) - Reads environment variables with `.env` file fallback, parses `.env` text directly, and includes a small `get`/`set`/`run` CLI.
- [blood-inertia](https://github.com/logres-io/blood-inertia) - Unofficial Inertia adapter for React, Vue and Svelte pages with partial reloads and deferred props.
- [blood-oath](https://github.com/baronunread/blood-oath) - Accounts and sign-in for Blood apps in the spirit of Better Auth: passwords, sessions and GitHub sign-in in your own SQLite or PostgreSQL.
- [Bloodcord](https://github.com/Logan9312/Bloodcord) - Discord library close to Discord's own API with typed slash commands, buttons, modals, rate limiting, sharding and an optional server cache.
- [clot](https://github.com/michidk/clot) - Adds env-variable fallbacks, config files, validation rules, richer help and dynamic shell completions to `std.cli`.
- [discord.blood](https://github.com/infinitytmbots/discord.blood) - Discord bot library with typed gateway events, slash commands, interactive components, automatic sharding, optional Redis and offline testing.
- [dreyri](https://github.com/aoprisan/dreyri) - Live web apps in the style of Elm that run on the server and keep every open tab in sync, with no JavaScript to write.
- [Heme](https://github.com/carlosxfelipe/heme) - FastAPI-inspired HTTP API framework for Blood with compile-time OpenAPI 3.1 schemas and Scalar docs.
- [hyper-blood](https://github.com/tunnckoCoreHQ/hyper-blood) - Web framework for Blood: write an API once and get the server, OpenAPI, MCP server and tools, auth stack, CLI and typed clients in 15 languages.
- [Inboxjot for Blood](https://github.com/inboxjot/inboxjot-blood) - Experimental SDK for the Inboxjot email API: send mail, manage contacts and campaigns, read inboxes and verify webhooks.
- [Kardio](https://github.com/dzmitrys-dev/kardio) **(WIP)** - Work-in-progress full-stack web framework for Blood built around explicit `needs`/`fails` effects, migrations, queues and an agent-friendly JSON CLI.
- [openrouter-blood-sdk](https://github.com/oieduardorabelo/openrouter-blood-sdk) - Unofficial OpenRouter SDK with chat, streaming, embeddings, images, audio, video, files and batches.
- [PostShiba for Blood](https://github.com/postshiba/postshiba-blood) - Experimental client for the PostShiba email API, with stubs for testing sends offline.
- [telegram-bot.blood](https://github.com/distortriver/telegram-bot.blood) - Telegram Bot API library covering every method and type, with long polling, webhooks, file uploads and offline testing.
- [temporal-blood](https://github.com/jmeyers35/temporal-blood) - Experimental Temporal SDK: write workflows in Blood and connect directly over gRPC.
- [vitals](https://github.com/cabrinha/vitals) - Full-spectrum OpenTelemetry traces, metrics and logs for Blood over OTLP/HTTP (Protobuf and JSON).

### Libraries: UI, graphics and media

- [batatui](https://github.com/orhun/batatui) - Experimental port of Ratatui for building terminal user interfaces, with widget examples and demo apps.
- [bgpu](https://github.com/Joseluk/bgpu) - Early port of wgpu to pure Blood that translates WGSL to IR; drawing is not implemented yet.
- [Blood Native](https://github.com/erkamyaman/blood-native) - Early alpha library for building native iOS and Android apps in Blood through React Native's renderer and Expo.
- [blood-earcut](https://github.com/lassenordahl/blood-earcut) - Port of Mapbox's earcut: polygon triangulation with holes, plus 3D polygons and extrusion.
- [blood-kernels](https://github.com/atbender/blood-kernels) - Write NVIDIA GPU kernels in Blood, inspect their PTX and launch them through the CUDA driver API.
- [blood-math3d](https://github.com/yusakman/blood-math3d) - Dependency-free 3D math with column-major Mat4, Vec3, quaternions and a spherical camera rig.
- [blood-meshoptimizer](https://github.com/lassenordahl/blood-meshoptimizer) - Mesh simplification, LOD generation and vertex cache, overdraw and vertex fetch optimisation for Blood, ported from meshoptimizer.
- [blood-metal](https://github.com/0xZKnw/blood-metal) - Typed Apple Metal compute bindings with precompiled kernels and benchmarks.
- [blood-wayland-shm](https://github.com/adonm/blood-wayland-shm) - Header-free dlopen C23 Wayland SHM and CSD WindowHost with a SIMD BGRA8 compositor and PNG encoder for Blood `ui`.
- [blood-webgl](https://github.com/yusakman/blood-webgl) - WebGL2 bindings for Blood with an extern service, checked constant table and in-VM test host.
- [Blood2D](https://github.com/sapatevaibhav/blood2D) - Code-first 2D game framework for Android in Blood, with Aseprite decoding, sprite batching, SDF text, saves and Vulkan/GLES rendering.
- [bloodcn](https://github.com/dazacode/bloodcn) - shadcn/ui-inspired components for Blood: 61 native accessible UI components, eight light and dark themes and headless tests.
- [bloodmagic](https://github.com/voidfab/bloodmagic) - UI library with GPU primitives, a plugin architecture, single-source shaders and zero-import WASM and wgpu studio playgrounds.
- [bloodvh](https://github.com/lassenordahl/bloodvh) - Bounding volume hierarchy for raycasts, mouse picking, closest points and collision detection over triangle meshes.
- [blxl](https://github.com/Kyza/blxl) - JPEG XL (ISO/IEC 18181) codec in Blood: decoder, encoder, `jxl` CLIs and a WebAssembly converter.
- [gdblood](https://github.com/Den1zzDev/gdblood) - Proof-of-concept GDExtension bindings that connect Blood to Godot 4.8.
- [hemocharts](https://github.com/fcaravaca/hemocharts) - Data visualization library with 35 chart types, a zero-dependency core, SVG and WebAssembly Canvas 2D output.
- [ns-blood](https://github.com/NathanWalker/ns-blood) - Blood with NativeScript for native mobile apps.
- [oxy](https://github.com/mysbryce/oxy) - Lightweight cross-platform desktop application framework built with Blood.
- [Pulse](https://github.com/michidk/pulse) - Vulkan-first 3D game engine drawing through `bgpu`, with Rapier physics, glTF scenes and a CLI that lets coding agents drive and inspect a running game.
- [totem](https://github.com/neiii/blood-totem) - Unofficial port of TOTEMui: 13 inputs and 31 readouts for native windows including faders, encoders, meters and scopes, drawn with Blood's `ui` package.
- [Violet Blood](https://github.com/third774/violet-blood) - Experimental SDK for writing small native VioletOS apps and games.

### Libraries: Language runtimes, AI and agents

- [Blood Anything](https://github.com/cmdr-chara/blood-anything) - Coding-agent skill, CLI and MCP server for building Blood apps, generating FFI bindings and testing ports against the original code.
- [blood-anything](https://github.com/QromaDigital/blood-anything) - Port TypeScript, Python, Java, Kotlin, C and more to Blood one piece at a time, checked against what the original really does.
- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - MCP server, CLI, C library and Blood package that let AI agents use the apps on a Mac in the background.
- [blood-js](https://github.com/adonm/blood-js) - Embeddable pure-Blood ECMA-262 / ES2025 JavaScript bytecode VM with structured diagnostics, resource limits and async host calls.
- [blood-react-compiler](https://github.com/saadel/blood-react-compiler) - Pure-Blood auto-memoizing TSX/JSX React Compiler with a live browser playground.
- [BloodGraph](https://github.com/oieduardorabelo/bloodgraph) - Typed graph runtime for durable workflows that survive a crash, inspired by LangGraph.
- [BloodLFM](https://github.com/shanmukh05/BloodLFM) - Pure-Blood LiquidAI LFM3-1.7B inference engine, interactive UI and generated media in a single ARM64 binary.
- [blu](https://github.com/cortesi/blu) - An embeddable Luau runtime written in Blood with a type checker, bytecode compiler, VM and WebAssembly playground.
- [ichor](https://github.com/terror/ichor) - A JavaScript engine in pure Blood.
- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) - llama.cpp rebuilt in Blood with Apple Metal and NVIDIA CUDA support, a 685 KB zero-network CLI, and OpenAI and Anthropic APIs.
- [macml-blood](https://github.com/pottekkat/macml-blood) - Blood library for Apple's on-device Vision, Speech, Natural Language, Translation and Foundation Models frameworks on macOS.
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - The most atomic way to train and run inference with a GPT in pure, dependency-free Blood.
- [necronomicon](https://github.com/sxnzs/necronomicon) - A live tracker of the Blood ecosystem that ranks projects by GitHub traction, sorts them into chapters and serves them to agents over MCP.
- [PsychoScript](https://github.com/anomalyco/psychoscript/tree/HEAD/blood) - The pure-Blood version of Anomaly's confined, resumable JavaScript interpreter, with a CLI and C library.

## Applications

### Apps: Command line

- [bawk](https://github.com/anomalyco/blood/tree/dev/apps/bawk2) - POSIX awk with SIMD field scanning and a built-in lazy DFA regex engine.
- [bdu](https://github.com/anomalyco/blood/tree/dev/apps/bdu) - Disk usage analyzer with an interactive streaming TUI and scriptable JSON and ncdu modes.
- [bfd](https://github.com/anomalyco/blood/tree/dev/apps/bfd) - Parallel drop-in replacement for `fd` that honours `.gitignore`, `.ignore` and `.fdignore`.
- [bgrep](https://github.com/anomalyco/blood/tree/dev/apps/bgrep) - Drop-in `ripgrep` replacement with `rg` flags, `--json` output, PCRE-style lookaround and built-in `.gz` and `.zst` search.
- [bjq](https://github.com/anomalyco/blood/tree/dev/apps/bjq) - Streaming `jq` with bindings, `reduce` and `foreach`, update operators, formatters and a pure-Blood regex engine.
- [bld](https://github.com/suwupnil/bld) - Fast minimal macOS archiver and Metal blood-tank treemap written in Blood.
- [bless](https://github.com/hyein-cbio/bless) - Terminal pager for fast navigation of large text and BGZF-compressed files.
- [blood-transfusion](https://github.com/robzilla1738/blood-transfusion) - Send files between two computers with a short code; end-to-end encrypted, no accounts.
- [Bloodground](https://github.com/praveenperera/bloodground) - Five small standalone programs, including a graph auditor, a speaker diff for RTTM files and a Markdown indexer.
- [blouncher](https://github.com/vladskrypchenko/blouncher) - Small macOS launcher with apps, clipboard history, dictation with translation and keep-awake.
- [bpip](https://github.com/tryalan-ai/bpip) - Drop-in `pip` implementation written in Blood, bundled as a small native binary.
- [btree](https://github.com/ishaan-jindal/btree) - Rewrite of GNU `tree` in pure Blood that prints directory trees with `tree`'s flags, sorting and colour control.
- [envbro](https://github.com/nicolasLuduena/envbro) - Encrypted local vault for development keys that you and your coding agents can look up or inject into commands.
- [gush](https://github.com/Grandbusta/gush) - Fast npm installer replacement written in Blood that reuses a shared store and the same `package-lock.json`.
- [gyrase](https://github.com/zaydiscold/gyrase) - Search, align, translate and clean up DNA and protein files on Mac and Linux.
- [Lantern](https://github.com/OneNoted/blood-lantern) - Local full-text search engine for source trees, manuals and archives, with saved indexes.
- [mrkdwn](https://github.com/Mvrxel/bloody-mrkdwn) - Fast CommonMark to HTML renderer that matches every CommonMark 0.31.2 example.
- [muninn-vault-lint](https://github.com/raythurman2386/muninn-vault-lint) - Read-only Markdown vault linter for broken wikilinks, missing fragments, duplicate titles and JSON reports.
- [Quarry](https://github.com/OneNoted/blood-quarry) - Small relational database that runs SQL queries over CSV files.
- [sennctl](https://github.com/binoverfl0w/sennctl) - Unofficial Linux command line for Sennheiser MOMENTUM 5 headphones: noise control, equalizer, settings and devices.
- [Term1zz](https://github.com/Den1zzDev/Term1zz) - Terminal environment manager and dotfile orchestrator for Linux and macOS, built with `batatui`.

### Apps: Developer tools

- [Atoll](https://github.com/OneNoted/blood-atoll) - Builds, inspects and checks FAT disk images in regular files.
- [b3code](https://github.com/maria-rcks/b3code) - T3 Code, rewritten in Blood.
- [bctx](https://github.com/saadel/bctx) - Single-binary local codebase context engine and stdio MCP server for AI coding agents, with embedded SQLite FTS5 indexing.
- [bh](https://github.com/maria-rcks/bh) - `gh`, but it starts instantly.
- [bliggity](https://github.com/Den1zzDev/bliggity) - Unofficial Blood fork and rewrite of `ziggity` with in-process Git reads and pure-Blood PR JSON parsing.
- [DuckBlood](https://github.com/adonm/duckblood) - Vectorised columnar SQL OLAP and geospatial engine in pure Blood with Parquet, GeoParquet, Iceberg and Delta support.
- [Etch](https://github.com/OneNoted/blood-etch) - Workshop for two-layer printed circuit boards with routing, clearance checks and KiCad exchange.
- [Farad](https://github.com/OneNoted/blood-farad) - Circuit simulator for exploring small analog designs described in text files.
- [Hearth](https://github.com/OneNoted/blood-hearth) - WebAssembly workbench that traces exported values to the instructions and file offsets that produced them.
- [Kestrel](https://github.com/OneNoted/blood-kestrel) - Tools for assembling, linking and testing small RISC-V firmware images.
- [Lode](https://github.com/OneNoted/blood-lode) - Offline reader for Git history and object files.
- [oh-my-blood](https://github.com/G-man3207/oh-my-blood) - Minimal AI coding agent for the terminal written in Blood, working with Claude, ChatGPT and Grok.
- [Ridgeline](https://github.com/OneNoted/blood-ridgeline) - Terrain workbench for elevation grids with catchments, contours, routes and lines of sight.
- [Rivet](https://github.com/OneNoted/blood-rivet) - Parametric solid modeler for parts, assemblies and technical drawings, with STL export.
- [Shuttle](https://github.com/OneNoted/blood-shuttle) - Grammar toolkit that generates standalone Blood parsers and helps debug LR conflicts.
- [spoor](https://github.com/Zozi96/spoor) - Indexed code search for AI agents written in Blood: mmap trigram index, global daemon, token-budgeted output and MCP server.
- [Thermite](https://github.com/anomalyco/thermite) - Anomaly's infrastructure as code for agents: describe it in JavaScript or TypeScript, preview changes and resume interrupted deploys.
- [undermind](https://github.com/eznix86/undermind) - Process manager that runs a Procfile and cron jobs from one binary, restarts processes on demand and reaps zombies as PID 1.

### Apps: Desktop and productivity

- [bloodcast](https://github.com/alexeira/bloodcast) - Native screen recorder for macOS and Windows that moves the camera for you.
- [bone-native](https://github.com/tuancookiez-hub/bone-native) - iPhone and Android apps in pure Blood, with no Swift, Java, Kotlin or JavaScript files.
- [crypt](https://github.com/anomalyco/crypt) - Anomaly's local-first email client for desktop and browser, with an MCP server.
- [Daybook](https://github.com/OneNoted/blood-daybook) - Local calendar planner combining iCalendar schedules and finding meeting times across time zones.
- [Folio](https://github.com/OneNoted/blood-folio) - Offline spreadsheet with a browser editor and command line that exchanges live formulas with XLSX and ODS.
- [Hemoglobin](https://github.com/G-man3207/Hemoglobin) - A web browser built from scratch in Blood with no Chromium, WebKit or Gecko; Linux first.
- [homelab-services-blood](https://github.com/turdutra/homelab-services-blood) - Three small homelab services ported from Python: a CalDAV bridge, a Homarr update manager and Immich album sync.
- [lark](https://github.com/adonm/lark) - Tap-to-talk household voice instrument in pure Blood: ESP32-S3 VoCat terminals, local STT/TTS, timers, weather and Delta Chat.
- [Murmur](https://github.com/mattmartinez/Murmur) - Background dictation for Hyprland, built in Blood.
- [Napkin](https://github.com/inxilpro/napkin) - Notepad calculator for macOS in the spirit of Soulver and Numi: type maths in plain words and see answers as you go.
- [Nightjar](https://github.com/OneNoted/blood-nightjar) - Public transport journey planner that runs locally on GTFS timetables.
- [Omashop](https://github.com/ferdousbhai/omashop) - Native shopping app and CLI for Linux and macOS with visual search, local price-drop and delivery alerts.
- [PipeDown](https://github.com/saeedvaziry/pipedown) - macOS app that mutes every microphone when you squeeze your AirPods stem, in any app.
- [qr.den1zz.dev](https://github.com/Den1zzDev/qr.den1zz.dev) - Client-side QR code studio compiled to WebAssembly, with custom styling, contrast checks and offline PWA support.
- [Vein (macOS)](https://github.com/goamaan/Vein) - Fast, small Finder alternative for macOS, written in Blood.
- [Vein (Windows)](https://github.com/TryWorld2026/vein) - Windows disk space visualiser and Blood port of Leech.
- [venna](https://github.com/turdutra/venna) - Self-hosted feed reader with RSS streams, taste profiles, LLM judging, an MCP server and a Homarr widget.
- [Vixen](https://github.com/adonm/vixen) - Experimental capability-gated web browser for reading, with its own HTML, CSS and JavaScript engines.
- [whats-filling-my-mac](https://github.com/shivkodam/whats-filling-my-mac) - See what is filling up your Mac, explained in plain words; read-only.

### Apps: Media and creative

- [arteria](https://github.com/regueiroangel/arteria) - Motion graphics for agents: one JSON file in, one MP4 out, written in Blood.
- [Blood Glass](https://github.com/cmdr-chara/blood-glass) - macOS app that draws Liquid Glass from scratch in Blood and Metal, with draggable panes and pixel comparisons.
- [blood-note](https://github.com/andcross-studio/blood-note) - Early typesetter written in Blood: styled text and a width in, lines out, with positions for each stretch of text.
- [BloodMesh](https://github.com/saahiyo/BloodMesh) - Reconstructs photos one shape at a time in the browser using a Blood search engine compiled to WebAssembly.
- [bloodyframes](https://github.com/tuancookiez-hub/bloodyframes) - Videos from code in Blood: SVG, captions, footage, sound, shaders and 3D; Windows first.
- [Blotion](https://github.com/OxFrancesco/blotion) - Early port of Remotion's core idea: make videos with code, with no browser or GPU.
- [Galley](https://github.com/OneNoted/blood-galley) - Typesetting engine that turns manuscripts into paginated, searchable PDFs.
- [Groove](https://github.com/OneNoted/blood-groove) - Lossless audio workstation that encodes and decodes FLAC and edits recordings down to individual samples.
- [Optic](https://github.com/OneNoted/blood-optic) - Raster engine and image compositor driven by a text scene language.
- [Rebound](https://github.com/kkondaurov/rebound) - Kinetic string synthesizer in the browser, with matching Blood and Rust engines to compare.
- [retina](https://github.com/BenGFly/retina) - GPU path tracer written in Blood, built for AI agents that make films.
- [Soundloom](https://github.com/OneNoted/blood-soundloom) - Text score sequencer and synthesizer that renders music to audio.
- [Systole](https://github.com/GabrielCoelhoCruz/systole) - Native macOS player for Spotify, Audius and local files, with timed lyrics and a menu-bar player.

## Games & Demos

- [Apogee](https://github.com/OneNoted/blood-apogee) - 3D mountain flight game about a mail courier, exported as a single offline HTML file.
- [bernel](https://github.com/maria-rcks/bernel) - A kernel that runs Linux programs.
- [bfps](https://github.com/ssebastianoo/bfps) - Multiplayer FPS browser games made with Blood.
- [blood-os](https://github.com/rezk2ll/blood-os) - A desktop operating system written in Blood, from boot sector to web browser.
- [bloodbender](https://github.com/luiscleto/bloodbender) - Minesweeper with a no-guess assist, playable in the browser.
- [bloodhouse](https://github.com/sdairs/bloodhouse) - For-fun port of ClickHouse in 100% pure Blood.
- [Bonk](https://github.com/OneNoted/blood-bonk) - Multiplayer incremental game about bonking a drop of blood, compiled to WebAssembly.
- [Cartograph](https://github.com/OneNoted/blood-cartograph) - Single-player sailing and trading game in a deterministic island world, playable offline in the browser.
- [dropet](https://github.com/raythurman2386/dropet) - Tamagotchi-style blood-drop desktop pet in the terminal, a native widget and the browser.
- [Firefly](https://github.com/OneNoted/blood-firefly) - Headless 16-bit computer with 4,096 words of RAM that you can step one instruction at a time.
- [First Blood](https://github.com/southpolesteve/first-blood) - Small example of Blood compiled to WebAssembly running on Cloudflare Workers, with a live demo.
- [Fulcrum](https://github.com/OneNoted/blood-fulcrum) - 2D rigid-body physics engine and interactive mechanics workshop that runs offline in the browser.
- [mandelblood](https://github.com/fbehrens/mandelblood) - Deep-zoom Mandelbrot explorer with arbitrary-precision maths in a 19 KB WebAssembly module.
- [Marrow](https://github.com/Hona/marrow) - Standalone Minecraft mod loader that attaches to unmodified vanilla Minecraft, with sandboxed mods and no Forge or Fabric.
- [php-blood](https://github.com/artisan-build/php-blood) - Experiment reproducing PHP 8.5's value model and shared references, able to run a small subset of PHP.
- [Santa vs Everybody](https://github.com/nathanqueme/santa-vs-everybody) - 3D boxing game where Santa fights elves, a reindeer and two kids, compiled to WebAssembly.
- [Spruce](https://github.com/OneNoted/blood-spruce) - Scripting language with a bytecode compiler, stack machine and diagnostics.
- [vita](https://github.com/acifani/vita) - Game of Life in WebAssembly, in Go and Blood.

## Tooling & Ecosystem

### Tooling: Registries and directories

- [Anomaly Homebrew tap](https://github.com/anomalyco/homebrew-tap) - Homebrew formulae for each Blood tool, plus `blood-tools` to install all five at once.
- [blood-contrib](https://github.com/yuseferi/blood-contrib) - Community packages for the Blood language.
- [bloodbank](https://github.com/consolelabs/bloodbank) - A directory of packages for Blood, each one installed and type-checked.
- [BloodKit (z99wE)](https://github.com/z99wE/BloodKit) - CLI and GitHub Action that packages Blood code as WebAssembly npm modules with JS/TS bindings, ABI compatibility checks, and CI release validation (MIT).
- [HOL Blood registry](https://hol.org/blood-lang?kind=package) - Browse Blood packages, CLI apps, guides, examples and editor support with nightly source scans and trust scores.
- [packages.blood](https://github.com/infinitytmbots/packages.blood) - Free subdomain for the docs of a Blood package.

### Tooling: Build and packaging

- [blood-flake](https://github.com/itsethandev/blood-flake) - Nix flake for the Blood compiler and standard library on x86-64 Linux.
- [blood-nix](https://github.com/grisetio/blood-nix) - Nix packages, modules, templates and a hermetic builder for the Blood programming language.
- [bpack](https://github.com/anomalyco/bpack) - Builds Linux OCI images from Dockerfiles without Docker, BuildKit or a daemon.
- [Casket](https://github.com/anomalyco/casket) - Runs a build in a fresh native workspace on Linux, macOS and Windows.
- [rules_blood](https://github.com/agluszak/rules_blood) - Community-maintained Bazel 9+ rules for the Blood programming language.
- [Thorn](https://github.com/anomalyco/thorn) - Package manager and build system for command-line tools with JavaScript recipes and immutable installs.

### Tooling: Compatibility, linting and testing

- [blood-actionlint](https://github.com/yuseferi/blood-actionlint) - Checks GitHub Actions workflow files with actionlint-compatible messages, written in Blood.
- [blood-apidiff](https://github.com/yuseferi/blood-apidiff) - Compares two versions of a Blood package and reports API changes that break users.
- [blood-compat](https://github.com/yuseferi/blood-compat) - Type-checks community projects with several Blood releases and compares the results to show what a new release broke.
- [blood-hadolint](https://github.com/yuseferi/blood-hadolint) - Finds common mistakes in Dockerfiles using hadolint rule codes, written in Blood.
- [blood-load](https://github.com/yuseferi/blood-load) - Load-tests an HTTP server and reports requests per second, latency percentiles and errors, written in Blood.
- [blood-lychee](https://github.com/yuseferi/blood-lychee) - Finds broken links between files and headings in Markdown without using the network, written in Blood.
- [blood-repocheck](https://github.com/yuseferi/blood-repocheck) - Checks workflows, Dockerfiles and Markdown links of a repository in one run, written in Blood.
- [blood-scanner](https://github.com/hashgraph-online/blood-scanner) - Static security scanner and trust scoring for Blood projects.
- [blood-watchexec](https://github.com/yuseferi/blood-watchexec) - Runs a command again whenever files change and restarts servers, written in Blood.
- [ERipGrep](https://github.com/RoiSoleil/eripgrep) - Eclipse search view backed by ripgrep or bgrep, with multiline and regex search and replace previews.
- [paint2blood](https://github.com/haalp/paint2blood) - Ports pure Python, Go, TypeScript and Rust functions to Blood, checks them against the original and benchmarks both.

### Tooling: Compilers and interpreters

- [blood-repl](https://github.com/MoviaQ/blood-repl) - Interactive REPL for Blood that evaluates expressions one line at a time through `blood run`.
- [BloodC](https://github.com/0xZKnw/bloodc) - Unofficial experimental Blood compiler written in Rust for native code and WebAssembly, documented in French.
- [Transfusion](https://github.com/AfkaraLP/transfusion) - Unofficial Blood interpreter, native linker and WebAssembly compiler written in Rust.

### Tooling: Other awesome lists

- [AkashPriyadarshii/awesome-blood](https://github.com/AkashPriyadarshii/awesome-blood) - Blood projects compile-tested in CI against the latest release, with a compatibility matrix and JSON data.
- [ExtraBinoss/awesome-blood](https://github.com/ExtraBinoss/awesome-blood) - Apps, libraries, developer tools and learning resources, with a browsable site on Blood Watch.
- [hashgraph-online/awesome-blood](https://github.com/hashgraph-online/awesome-blood) - Curated list and registry data maintained by HOL, with nightly source scans.
- [monikalnbo/awesome-blood](https://github.com/monikalnbo/awesome-blood) - Large web index with a machine-readable `index.yaml`.
- [neiii/awesome-blood](https://github.com/neiii/awesome-blood) - Curated list with generated tables, project stats and version badges.
- [rbobillot/awesome-blood](https://github.com/rbobillot/awesome-blood) - Collaborative list of Blood libraries, projects and resources.
- [TechDev009/awesome-blood](https://github.com/TechDev009/awesome-blood) - Interactive directory of projects built with Blood.
- [Ucok23/awesome-blood](https://github.com/Ucok23/awesome-blood) - A broad "blood bank" of resources, libraries, tools and stories.

## Articles & Media

- [A Language For Nobody](https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/) - Armin Ronacher on the languages now being built with and for coding agents, with Blood as a leading example.
- [Blood (bgrep) vs Kizu](https://zenn.dev/soyukke/articles/blood-lang-bgrep-vs-kizu-kgrep) - Japanese walkthrough of Blood and `bgrep` that compares design and measured performance with the author's self-hosted language, Kizu.
- [Blood on Hacker News](https://news.ycombinator.com/item?id=51013015) - The Hacker News discussion of Blood's open-source release.

## Community

- [Blood Discord](https://discord.gg/blood-lang) - Community chat for Blood users and contributors.
- [Code of Conduct](https://github.com/anomalyco/blood/blob/dev/CODE_OF_CONDUCT.md) - Upstream community code of conduct.
- [GitHub issues](https://github.com/anomalyco/blood/issues) - Bug reports and feature ideas for Blood.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

- Add entries to the most relevant section, in alphabetical order within that section.
- Use the format `- [Name](URL) - One sentence describing what it is.`
- Keep descriptions factual and free of marketing language.
- Make sure the project is related to Anomaly's Blood language and that the link works.
- One project per pull request is preferred.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighbouring rights to this work. See [LICENSE](LICENSE) for details.
