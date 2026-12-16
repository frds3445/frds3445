# Filipe Ribeiro

**Lead Software Engineer & Systems Architect** | São Paulo, Brazil (`UTC-3`, full overlap with US Eastern & European hours)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Filipe_Ribeiro-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/filipe-ribeiro-382b25376/) [![Live Architecture Stage](https://img.shields.io/badge/Live_Vitrine-kalopsia.me-08142C?style=flat-square)](https://kalopsia.me) [![Email](https://img.shields.io/badge/Email-devfiliperibeiro%40gmail.com-163264?style=flat-square)](mailto:devfiliperibeiro@gmail.com)

---

### Production Systems Profile

Full-stack systems architect specializing in multi-tenant **TypeScript / PostgreSQL** platforms, **AI agent runtime security (`MCP` & `LangGraph`)**, **Cloudflare Edge** infrastructure, and **Linux / Docker** operations.

- **Multi-Tenant Web Platforms & Real-Time Operations:** Architect and operate production ecosystems backed by **100+ PostgreSQL tables** and **~20 containerized Linux/Docker services** (`TypeScript`, `Next.js`, `React`, `Drizzle ORM`), covering real-time WebSockets RBAC CRMs, chunked media pipelines, webhook billing/licensing engines, and automated PDF/spreadsheet reconciliation.
- **Governed Multi-Agent AI Infrastructure (`MCP`, `LangGraph`, `Python`):** Production stateful orchestration persisted in PostgreSQL, custom **Model Context Protocol (MCP)** gateways with tool-call auditing, long-term memory (`Mem0`), local embeddings (`ONNX Runtime`), observability (`Langfuse`), and Python media microservices.
- **Serverless Edge & Systems Security (`Cloudflare Workers`, `Rust`, `Linux`):** Zero-dependency binary Protocol Buffer codecs, SQL-to-KV failover proxies, Linux `Bubblewrap` / `PEP 578` sandboxes, and upstream Rust consensus/WASM ABI security patches merged into open-source Layer-2 protocols.

---

### Reference Open-Source Engineering Suite (Zero-Dependency / MIT)

Core standalone architectures distilled from production systems without leaking private client code or live credentials:

| Repository | Stack | Engineering Focus | Live Demo / Verification |
| :--- | :--- | :--- | :--- |
| **[aegis-mcp-sandbox](https://github.com/frds3445/aegis-mcp-sandbox)** | Python 3.10+ (Stdlib) | `Bubblewrap` namespaces, irreversible `PEP 578` runtime hook, in-RAM AST gadget verifier, `HMAC-SHA256` chained MCP JSON-RPC gateway | `4/4` unit tests (`unittest`) |
| **[edge-resilience-kit](https://github.com/frds3445/edge-resilience-kit)** | TypeScript / Web Crypto | Cloudflare D1/SQL-to-KV write-through circuit breaker, binary `Protobuf` wire codec, `PBKDF2`/`JWT` without fallbacks, OWASP proxy headers | `4/4` tests (`node --test`) |
| **[ootle-guard](https://github.com/frds3445/ootle-guard)** | Rust / WASM / CBOR | Pre-flight manifest firewall, RFC 8949 bounded CBOR substate inspector, time-locked circuit-breaker treasury contract | [Live App](https://frds3445.github.io/ootle-guard/) (`cargo test` + Node) |
| **[zero-dep-pdf-ledger](https://github.com/frds3445/zero-dep-pdf-ledger)** | TypeScript / Web Streams | Native `DecompressionStream` PDF `/FlateDecode` parser, integer-cents multi-account ledger, Crockford Base32 `HMAC-SHA256` seals | `3/3` tests (`node --test`) |
| **[pg-bidirectional-jwt-sync](https://github.com/frds3445/pg-bidirectional-jwt-sync)** | PostgreSQL / TypeScript | Bidirectional `SECURITY DEFINER` triggers keeping `FORCE RLS` domain tables as SSOT while projecting claims for 0ms Edge auth | `2/2` contract tests (`node --test`) |
| **[jwst-spectral-sonification](https://github.com/frds3445/jwst-spectral-sonification)** | TypeScript / React / WebAudio | Real-time cylindrical cavity DSP synthesizer over MAST/STScI & NASA PSG exoplanet spectra with Popperian bare-rock control | [Live Synthesizer](https://kalopsia.me/jwst) |

---

### Selected Merged Upstream Security & Systems Pull Requests

- **[tari-project/tari-ootle#3711](https://github.com/tari-project/tari-ootle/pull/3711)** | `fix(transaction): cap serde deserialization of Blobs, BlobHashes, and blob_sizes at MAX_BLOBS` *(DoS / unbounded allocation prevention)*
- **[tari-project/tari-ootle#3710](https://github.com/tari-project/tari-ootle/pull/3710)** | `fix(engine_types): validate revealed amounts and balance proof encoding before statement crypto` *(Cryptographic boundary validation)*
- **[tari-project/tari-ootle#3689](https://github.com/tari-project/tari-ootle/pull/3689)** | `fix(template_abi): panic on truncated length prefix in next_arg and check overflow in encode_v1_packed_size` *(WASM ABI memory/panic hardening)*
- **[tari-project/tari-ootle#3688](https://github.com/tari-project/tari-ootle/pull/3688)** | `fix(ootle_sdk_core): validate final_decision and preserve abort_code when execution_result is None` *(Consensus execution state integrity)*
- **[tari-project/tari-ootle#3685](https://github.com/tari-project/tari-ootle/pull/3685)** | `fix(wallet_cli): fix submit fee panic and manifest blobs, duplicate pay_fee, and --dump-outputs-into` *(Transaction fee-intent correctness)*

Browse all merged external contributions: [Merged External PRs (`frds3445`)](https://github.com/pulls?q=is%3Apr+author%3Afrds3445+is%3Amerged+-user%3Afrds3445)

---

### Core Technical Stack

- **Languages:** TypeScript, Python, SQL (PostgreSQL), Rust, Go
- **Web & Edge:** Next.js, React 19, Node.js, WebSockets, Cloudflare Workers / Pages / D1 / KV, WebAudio API
- **Data & Security:** PostgreSQL (`RLS`, triggers, composite B-tree tuning), Drizzle ORM, Web Crypto (`PBKDF2`, `HMAC-SHA256`), `Bubblewrap`, `PEP 578`, RFC 8949 CBOR, Protocol Buffers
- **AI & Agent Infrastructure:** Model Context Protocol (`MCP`), `LangGraph`, `Mem0`, `ONNX Runtime`, `Langfuse`
- **Operations:** Linux, Docker, CI/CD, Grafana Loki, Sentry, OpenTelemetry
