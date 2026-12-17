# Filipe Ribeiro

Systems Architect & Security Engineer | São Paulo, Brazil (UTC-3, full overlap with US Eastern and European hours)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Filipe_Ribeiro-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/filipe-ribeiro-382b25376/) [![Live Architecture Stage](https://img.shields.io/badge/Live_Vitrine-kalopsia.me-08142C?style=flat-square)](https://kalopsia.me) [![Email](https://img.shields.io/badge/Email-frds3445%40gmail.com-163264?style=flat-square)](mailto:frds3445@gmail.com)

## Engineering Focus

I build and audit concurrent systems backends, Layer-1/Layer-2 protocol security boundaries, multi-tenant PostgreSQL platforms, and sandboxed AI tool gateways across **Rust, Go, TypeScript, Python, and SQL**.

My background spans low-level WASM ABI and BFT consensus security research, zero-dependency Go network middleware, multi-tenant web platforms exceeding 100 PostgreSQL tables and roughly 20 containerized Linux and Docker services (`TypeScript`, `Next.js`, `React`, `Drizzle ORM`), and isolated AI agent runtimes (`LangGraph`, `MCP`, `bubblewrap`, `PEP 578`, `ONNX Runtime`).

## Open-Source Engineering Suite (MIT)

Seven standalone reference implementations distilled from production systems and protocol security audits without exposing proprietary source code or live infrastructure:

| Repository | Stack | Core Mechanisms | CI Verification |
| :--- | :--- | :--- | :--- |
| [ootle-guard](https://github.com/frds3445/ootle-guard) | Rust / WASM / CBOR | Pre-flight manifest firewall, FIPS 180-4 SHA-256 commitment vault, RFC 8949 CBOR inspector ([Live Workbench](https://frds3445.github.io/ootle-guard/)) | `8/8` Rust tests + Node suite |
| [go-otel-tenant-gateway](https://github.com/frds3445/go-otel-tenant-gateway) | Go 1.23 (Stdlib) | W3C `traceparent` propagation, `AES-256-GCM` tenant session envelopes, bounded token-bucket limiter, circuit breaker, PostgreSQL `SET LOCAL` guard | `6/6` tests (`go test -race`) |
| [aegis-mcp-sandbox](https://github.com/frds3445/aegis-mcp-sandbox) | Python 3.12 (Stdlib) | Linux `bwrap` namespaces with linker env scrubbing, irreversible `PEP 578` `os.open`/realpath hook, AST verifier | `6/6` tests (`unittest`) |
| [edge-resilience-kit](https://github.com/frds3445/edge-resilience-kit) | TypeScript / Web Crypto | SQL-to-KV timeout circuit breaker, 5-byte bounded `Protobuf` codec, RFC 8725 `HS256` JWT / `PBKDF2`, strict headers | `6/6` tests (`node --test`) |
| [pg-bidirectional-jwt-sync](https://github.com/frds3445/pg-bidirectional-jwt-sync) | PostgreSQL / TypeScript | `SECURITY DEFINER` triggers (`search_path = ''`, revoked public execute) keeping `FORCE RLS` domain tables in sync with Edge JWT claims | `4/4` tests (`node --test`) |
| [zero-dep-pdf-ledger](https://github.com/frds3445/zero-dep-pdf-ledger) | TypeScript / Web Streams | Native `DecompressionStream` `/FlateDecode` parser (8 MiB CWE-409 limit), integer-cents ledger, Crockford `HMAC-SHA256` seals | `5/5` tests (`node --test`) |
| [jwst-spectral-sonification](https://github.com/frds3445/jwst-spectral-sonification) | TypeScript / React 19 / WebAudio | Real-time cylindrical DSP synthesizer and statistical comparison over archival JWST exoplanet spectra ([Live App](https://kalopsia.me/jwst)) | `4/4` DSP tests + Vite build |

## Upstream Protocol Fixes & Security Research

1. [tari-project/tari-ootle#3711](https://github.com/tari-project/tari-ootle/pull/3711): `fix(transaction): cap serde deserialization of Blobs, BlobHashes, and blob_sizes at MAX_BLOBS` (DoS and unbounded allocation guard in Rust)
2. [tari-project/tari-ootle#3710](https://github.com/tari-project/tari-ootle/pull/3710): `fix(engine_types): validate revealed amounts and balance proof encoding before statement crypto` (Cryptographic boundary checks in Rust)
3. [tari-project/tari-ootle#3689](https://github.com/tari-project/tari-ootle/pull/3689): `fix(template_abi): panic on truncated length prefix in next_arg and check overflow in encode_v1_packed_size` (WASM ABI memory safety in Rust)
4. [tari-project/tari-ootle#3688](https://github.com/tari-project/tari-ootle/pull/3688): `fix(ootle_sdk_core): validate final_decision and preserve abort_code when execution_result is None` (Consensus state integrity in Rust)
5. [tari-project/tari-ootle#3685](https://github.com/tari-project/tari-ootle/pull/3685): `fix(wallet_cli): fix submit fee panic and manifest blobs, duplicate pay_fee, and --dump-outputs-into` (Fee-intent transaction execution in Rust)
6. [neo-project/neo#4868](https://github.com/neo-project/neo/pull/4868): `Validate committee-only native methods before argument conversion` (Layer-1 VM DoS and stack-state fix merged from coordinated disclosure on pre-authorization `ECPoint[]` decompression)

**Coordinated Vulnerability Disclosures & Cryptographic Audits:** Beyond public upstream merges, I have `6` accepted High-severity private security advisories currently under maintainer embargo across Rust BFT consensus, P2P framing, WASM substate execution, and FHE zero-knowledge proof libraries (plus `1` patched Layer-1 advisory awaiting publication), alongside [12 public post-quantum Bitcoin (`BIP-360 P2MR / SHRINCS`) and DeFi invariant verification gists](https://gist.github.com/frds3445).

Full public contribution history: [Merged External PRs (`frds3445`)](https://github.com/pulls?q=is%3Apr+author%3Afrds3445+is%3Amerged+-user%3Afrds3445)

## Technical Stack

| Domain | Technologies |
| :--- | :--- |
| Languages | Rust, Go, TypeScript, Python, SQL (PostgreSQL) |
| Web and Edge | Next.js, React 19, Node.js, Go `net/http`, WebSockets, Cloudflare Workers, Pages, D1, KV, WebAudio API |
| Data and Security | PostgreSQL (`RLS`, triggers, B-tree indexing), Drizzle ORM, AES-256-GCM, Web Crypto (`PBKDF2`, `HMAC-SHA256`), `bubblewrap`, `PEP 578`, RFC 8949 CBOR |
| Agent Infrastructure | Model Context Protocol (`MCP`), `LangGraph`, `Mem0`, `ONNX Runtime`, `Langfuse` |
| Systems and Ops | Linux, Docker, GitHub Actions (`ubuntu-latest`, SHA-pinned actions), OpenTelemetry W3C Trace Context, Grafana Loki, Sentry |
