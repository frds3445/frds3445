# Filipe Ribeiro

Senior Systems Architect and Full-Stack Engineer | São Paulo, Brazil (UTC-3, full overlap with US Eastern and European hours)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Filipe_Ribeiro-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/filipe-ribeiro-382b25376/) [![Live Architecture Stage](https://img.shields.io/badge/Live_Vitrine-kalopsia.me-08142C?style=flat-square)](https://kalopsia.me) [![Email](https://img.shields.io/badge/Email-devfiliperibeiro%40gmail.com-163264?style=flat-square)](mailto:devfiliperibeiro@gmail.com)

## Engineering Focus

I build and maintain multi-tenant PostgreSQL and TypeScript backends, sandboxed AI tool gateways, and Cloudflare Edge services.

My production background spans multi-tenant platforms exceeding 100 PostgreSQL tables and roughly 20 containerized Linux and Docker services (`TypeScript`, `Next.js`, `React`, `Drizzle ORM`), covering WebSocket event hubs, chunked media upload pipelines, payment webhooks, and integer-cents financial ledger reconciliation. In agent tooling, I work with persistent state graphs (`LangGraph`), Model Context Protocol (`MCP`) permission boundaries, Linux namespace sandboxing (`bubblewrap`, `PEP 578`), and local vector/embedding runtimes (`ONNX Runtime`). At the network edge and L2 layer, I write zero-dependency binary wire codecs, Web Crypto authentication primitives, and security fixes for Rust smart-contract runtimes.

## Open-Source Engineering Suite (MIT)

Six standalone reference implementations distilled from production systems without leaking proprietary source code or live credentials:

| Repository | Stack | Core Mechanisms | CI Verification |
| :--- | :--- | :--- | :--- |
| [aegis-mcp-sandbox](https://github.com/frds3445/aegis-mcp-sandbox) | Python 3.12 (Stdlib) | Linux `bwrap` namespaces with linker env scrubbing, irreversible `PEP 578` `os.open`/realpath hook, AST verifier | `6/6` tests (`unittest`) |
| [edge-resilience-kit](https://github.com/frds3445/edge-resilience-kit) | TypeScript / Web Crypto | SQL-to-KV timeout circuit breaker, 5-byte bounded `Protobuf` codec, RFC 8725 `HS256` JWT / `PBKDF2`, strict headers | `6/6` tests (`node --test`) |
| [ootle-guard](https://github.com/frds3445/ootle-guard) | Rust / ES2022 / CBOR | Pre-flight manifest firewall, FIPS 180-4 SHA-256 commitment vault, RFC 8949 CBOR inspector ([Live Workbench](https://frds3445.github.io/ootle-guard/)) | `8/8` Rust tests + Node suite |
| [zero-dep-pdf-ledger](https://github.com/frds3445/zero-dep-pdf-ledger) | TypeScript / Web Streams | Native `DecompressionStream` `/FlateDecode` parser (8 MiB CWE-409 limit), integer-cents ledger, Crockford `HMAC-SHA256` seals | `5/5` tests (`node --test`) |
| [pg-bidirectional-jwt-sync](https://github.com/frds3445/pg-bidirectional-jwt-sync) | PostgreSQL / TypeScript | `SECURITY DEFINER` triggers (`search_path = ''`, revoked public execute) keeping `FORCE RLS` domain tables in sync with Edge JWT claims | `4/4` tests (`node --test`) |
| [jwst-spectral-sonification](https://github.com/frds3445/jwst-spectral-sonification) | TypeScript / React 19 / WebAudio | Real-time cylindrical DSP synthesizer and statistical comparison over archival JWST exoplanet spectra ([Live App](https://kalopsia.me/jwst)) | `4/4` DSP tests + Vite build |

## Selected Merged Upstream Pull Requests

1. [tari-project/tari-ootle#3711](https://github.com/tari-project/tari-ootle/pull/3711): `fix(transaction): cap serde deserialization of Blobs, BlobHashes, and blob_sizes at MAX_BLOBS` (DoS and unbounded allocation guard)
2. [tari-project/tari-ootle#3710](https://github.com/tari-project/tari-ootle/pull/3710): `fix(engine_types): validate revealed amounts and balance proof encoding before statement crypto` (Cryptographic boundary checks)
3. [tari-project/tari-ootle#3689](https://github.com/tari-project/tari-ootle/pull/3689): `fix(template_abi): panic on truncated length prefix in next_arg and check overflow in encode_v1_packed_size` (WASM ABI memory safety)
4. [tari-project/tari-ootle#3688](https://github.com/tari-project/tari-ootle/pull/3688): `fix(ootle_sdk_core): validate final_decision and preserve abort_code when execution_result is None` (Consensus state integrity)
5. [tari-project/tari-ootle#3685](https://github.com/tari-project/tari-ootle/pull/3685): `fix(wallet_cli): fix submit fee panic and manifest blobs, duplicate pay_fee, and --dump-outputs-into` (Fee-intent transaction execution)

Full external contribution history: [Merged External PRs (`frds3445`)](https://github.com/pulls?q=is%3Apr+author%3Afrds3445+is%3Amerged+-user%3Afrds3445)

## Technical Stack

| Domain | Technologies |
| :--- | :--- |
| Languages | TypeScript, Python, SQL (PostgreSQL), Rust, Go |
| Web and Edge | Next.js, React 19, Node.js, WebSockets, Cloudflare Workers, Pages, D1, KV, WebAudio API |
| Data and Security | PostgreSQL (`RLS`, triggers, B-tree indexing), Drizzle ORM, Web Crypto (`PBKDF2`, `HMAC-SHA256`), `bubblewrap`, `PEP 578`, RFC 8949 CBOR |
| Agent Infrastructure | Model Context Protocol (`MCP`), `LangGraph`, `Mem0`, `ONNX Runtime`, `Langfuse` |
| Systems and Ops | Linux, Docker, GitHub Actions (`ubuntu-latest`, SHA-pinned actions), Grafana Loki, Sentry, OpenTelemetry |
