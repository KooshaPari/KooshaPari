# 👋
No longer a student and therefore the schizo vibing of last 2yrs no longer has any meaningful educational roi.
hire me tho :)

Early-career software engineer based in Santa Monica, strongest in Go, with experience across backend services, TypeScript/React applications, AI-assisted delivery, developer tooling, and open-source integrations. I also have a background in technical product/program work and physical-product commercialization. Some ecosystem projects use Rust and other languages through agent-assisted development; repository implementation language should not be read as my personal fluency.

[![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/KooshaPari/KooshaPari/total)](https://github.com/KooshaPari/KooshaPari/releases)

## Selected Engineering Work

### [ShareCLI](https://github.com/KooshaPari/sharecli)

Rust/Tokio OS-adjacent runtime for high-concurrency coding-agent workloads, including process supervision, resource-pressure awareness, duplicate-command coalescing, thermal/contention gating, optional FUSE interception, health checks, and Prometheus telemetry.

### [Substrate](https://github.com/KooshaPari/substrate)

Rust/Go AI dispatch and routing substrate with streaming provider routing, rate limiting, retries, fallback chains, circuit breakers, per-session budgets, audit logging, hot-reloaded configuration, and HTTP/CLI/MCP interfaces.

### [phenotype-omlx](https://github.com/KooshaPari/phenotype-omlx)

OMLX-derived local-inference research stack extending MLX with multi-backend routing, Rust performance cores, speculative decoding, quantization, concurrent execution, model evaluation, and Apple-Silicon kernel experiments.

### [BytePort](https://github.com/KooshaPari/BytePort)

Declarative GitHub-to-cloud deployment platform with authenticated Go APIs, AWS provisioning, service registration, and deployment observability.

### [Tracera](https://github.com/KooshaPari/Tracera)

Rust traceability and audit infrastructure connecting software artifacts, evidence, agent activity, and delivery state across server, CLI, edge, and MCP interfaces.

### [CLIProxyAPI++](https://github.com/KooshaPari/cliproxyapi-plusplus)

Extended open-source multi-provider AI proxy work covering provider-aware routing, authentication, quotas, operational controls, diagnostics, and integration with broader agent infrastructure.

## Additional Work

- [AgilePlus](https://github.com/KooshaPari/AgilePlus)
- [ForgeCode](https://github.com/KooshaPari/forgecode)
- [Civis](https://github.com/KooshaPari/Civis)
- [Phenotype Journeys](https://github.com/KooshaPari/phenotype-journeys)
- [hwLedger](https://github.com/KooshaPari/hwLedger)

## External Open Source Contributions

### [OmniRoute](https://github.com/diegosouzapw/OmniRoute) — External Contributor

**Merged upstream contributor** — see the linked live PR history for current contributions and reviewable changes.

Contributed across routing intelligence, provider integrations, reliability hardening, API/protocol compatibility, and operational tooling.

Highlights:
- Bifrost auto-fallback cooldown and latency/speed-optimized routing
- OpenAPI 3.0 + Redoc API documentation
- Provider-manifest infrastructure and integrations (Factory.ai, MiniMax M3, xAI, Bailian, OpenAI-compatible MCP Responses)
- Reliability hardening across cooldowns, fallback caches, and stream lifetime
- Contributions named in 21 upstream releases; personally acknowledged by the maintainer

[View merged contributions → upstream PR search](https://github.com/diegosouzapw/OmniRoute/pulls?q=author%3AKooshaPari)

## Earlier Work

[Frostify](https://github.com/KooshaPari/Frostify) — substantially customized Spicetify theme released in 2020; packaged GitHub release accumulated 3,350+ release-asset downloads.

## Development gates

| Gate | Command | What it enforces |
|---|---|---|
| Pre-commit hook | auto on commit (enabled by `npm install`) | Runs the anti-pattern detector + test suite for any commit touching `scripts/` or `tests/` |
| Anti-pattern detector | `bash scripts/anti-pattern-detector.sh` | 27 UX/WCAG/size patterns (4.5:1 contrast, `<main>` per page, timer cleanup, 500-line hard limit with 350-line target warnings, ...) |
| Test suite | `npm test` | 699 node:test assertions incl. publication byte-match gates |
| Production build | `npm run stage:publication` | Content-hashed CSS/JS bundles, prerender, minify into `dist/`, then sync `dist/` -> `.vercel/output/static` |

Fresh-clone setup: `npm install && npm run stage:publication && npm test`.
