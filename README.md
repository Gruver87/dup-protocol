<p align="center">
  <a href="https://github.com/Gruver87">
    <img src="https://raw.githubusercontent.com/Gruver87/Gruver87/main/assets/card-dup-protocol.png" alt="dup-protocol — Hybrid Rust+Python L1 Industrial Pin" width="880" />
  </a>
</p>

# DUP Protocol — R&D archive

**English** · [Русский](README.ru.md)

> **This is an R&D archive. Not a public mainnet. Not audited. Not a commercial product. Not a listed asset.**

![DUP Protocol — industrial pin](docs/assets/repo-banner.svg)

**Brand:** [DUP Labs](docs/BRAND.md) · author Uladzimir Dabranski (D.U.P.).  
Python orchestrates; Rust (`abs_native`) owns crypto, satoshi state roots, RocksDB, EVM kernels. Local prod-profile mesh (chain ID **778888**) with reproducible evidence packs.

Former name: Absolute Blockchain Ultimate Hybrid — same pin; repo [`dup-protocol`](https://github.com/Gruver87/dup-protocol).

[![Release](https://img.shields.io/github/v/release/Gruver87/dup-protocol?include_prereleases&sort=semver&label=release)](https://github.com/Gruver87/dup-protocol/releases/tag/v1.3.1339-tip-v2-industrial)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Tests CI](https://github.com/Gruver87/dup-protocol/actions/workflows/test.yml/badge.svg?branch=master)](https://github.com/Gruver87/dup-protocol/actions/workflows/test.yml)
[![Docker CI](https://github.com/Gruver87/dup-protocol/actions/workflows/docker-prod-image.yml/badge.svg?branch=master)](https://github.com/Gruver87/dup-protocol/actions/workflows/docker-prod-image.yml)
[![Security checks](https://github.com/Gruver87/dup-protocol/actions/workflows/security-audit.yml/badge.svg?branch=master)](https://github.com/Gruver87/dup-protocol/actions/workflows/security-audit.yml)

**Pins:** TCP+TLS tip-v2 soak [`375d14f`](docs/evidence/runs/375d14f/) · tag [`v1.3.1339-tip-v2-industrial`](https://github.com/Gruver87/dup-protocol/releases/tag/v1.3.1339-tip-v2-industrial); rust-libp2p STRICT [`pin-libp2p-strict-48h`](docs/evidence/runs/pin-libp2p-strict-48h/) · tag [`v1.3.1340-libp2p-industrial-mesh`](https://github.com/Gruver87/dup-protocol/releases/tag/v1.3.1340-libp2p-industrial-mesh). External firm audit pending. Matrix: [EVIDENCE_MATRIX](docs/EVIDENCE_MATRIX.md) · ADRs: [docs/adr/](docs/adr/) (22).

Sibling R&D (not pin evidence): [`dup-protocol-experimental`](https://github.com/Gruver87/dup-protocol-experimental). Diligence / grants / HTP → [`docs/ARCHIVE.md`](docs/ARCHIVE.md).

## What this is

- An L1 chain in Python + Rust, with a local 3-node mesh and reproducible evidence packs.
- ADR discipline (0001–0012, 0014–0022; 0013 unused).
- Soak / phase packs under [`docs/evidence/`](docs/evidence/) — PASS only with a link to the artifact.

## What this is not

- Not a public mainnet.
- Not an external firm audit PDF.
- Not a listed ABS token.
- Not a commercial SaaS product.

## Proven vs not

| Claim | Status | Proof |
|-------|--------|-------|
| Docker / local mesh bring-up | **Proven** | CI · `docker_prod_3node` |
| 3-node prod-profile sync (chain ID **778888**) | **Proven** | shared genesis · Path A catch-up |
| Mesh `/health/ready` (stable peers) | **Wave A/D local PASS** | `ready-check` ×3 · dual-dial · soft-refuse |
| Tip encoding v2 + satoshi apply | **Wave C local PASS** | `b_satoshi` · [79472a111cd5](docs/evidence/runs/79472a111cd5/) |
| Failover + signed tx + EVM on mesh | **Proven** | Jul 2026 suite |
| 48h soak (Jul float tip) | **PASS** (historical) | `logs/soak_report_48h.json` |
| 48h soak tip-v2 (`b_satoshi`) | **PASS** Aug 5–7 2026 | [375d14f](docs/evidence/runs/375d14f/) · fail=0 · mesh_warn=0 |
| Phase 3 ops cutover dry-run | **PASS** | [phase3-da25c34](docs/evidence/runs/phase3-da25c34/) |
| Phase 4 audit binder | **READY** | [phase4-691329c](docs/evidence/runs/phase4-691329c/) |
| Public mainnet / listed ABS / firm audit PDF | **No** | [MAINNET_GAP_ANALYSIS](docs/MAINNET_GAP_ANALYSIS.md) |
| Bridge on live mesh | **OFF** | by design until L1 cutover |
| rust-libp2p on this pin (ADR 0020) | **Working-tip** · STRICT 48h **PASS** 2026-10-18–20 (clean `c5ac635c`) | [`pin-libp2p-strict-48h`](docs/evidence/runs/pin-libp2p-strict-48h/) · tag [`v1.3.1340-libp2p-industrial-mesh`](https://github.com/Gruver87/dup-protocol/releases/tag/v1.3.1340-libp2p-industrial-mesh) · not mainnet |
| Long-Range on this pin | **Lab code, prod switch off** | ADR 0017 · `feature_long_range=false` on prod/staging · not BLS · not a pin soak |

## Evidence snapshot

| When | What |
|------|------|
| Jul 19–21 | 48h soak **PASS** (float tip; historical) |
| Aug 2–4 | tip-v2 48h **FAIL** (historical only) |
| Aug 5–7 | tip-v2 48h **PASS** — [375d14f](docs/evidence/runs/375d14f/) |
| Aug 7 | Phase 3 **PASS** · Phase 4 binder **READY** · tag **`v1.3.1339-tip-v2-industrial`** |
| Oct 8 | libp2p window **VOID** (power-off) |
| Oct 11 | libp2p window stopped at 44.2h — **not PASS** |
| Oct 15–17 | rust-libp2p STRICT 48h **PASS** (dirty `c1c281f`) — archived [pin-libp2p-strict-48h-dirty-c1c281f](docs/evidence/runs/pin-libp2p-strict-48h-dirty-c1c281f/) |
| Oct 18–20 | rust-libp2p STRICT 48h **PASS** (clean `c5ac635c`) — [pin-libp2p-strict-48h](docs/evidence/runs/pin-libp2p-strict-48h/) · tag [v1.3.1340-libp2p-industrial-mesh](https://github.com/Gruver87/dup-protocol/releases/tag/v1.3.1340-libp2p-industrial-mesh) |

Full ledger: [EVIDENCE_MATRIX](docs/EVIDENCE_MATRIX.md).

## Maturity

| Area | Level |
|------|-------|
| L1 core · REST/Explorer · TX/EVM on mesh · Rocks path | Hardened R&D / Proven |
| P2P under TCP+TLS session churn | Partial (soft-refuse yes; session churn open). Working-tip mesh is rust-libp2p. |
| Failover + tip-v2 48h soak | Proven (operator-local evidence) |
| Bridge / Lightning / Plasma / WASM / ZK / PQ | Ports or R&D only — **OFF** industrial mesh |
| Public mainnet | **Not launched** |

More: [`docs/LIMITS.md`](docs/LIMITS.md).

## Tokenomics (in-repo model)

| Param | Value |
|-------|-------|
| Symbol | **ABS** |
| Max supply | **221 000 000** |
| Founder (D.U.P.) | **17.4%** |

`runtime/tokenomics.py` · `GET /tokenomics` — **not** a listed token.

## Operator quick path

```bash
git clone https://github.com/Gruver87/dup-protocol.git && cd dup-protocol
pip install -r requirements.txt && cp .env.example .env
```

| OS | Build native | Self-check | Run |
|----|--------------|------------|-----|
| Windows | `.\scripts\build_native.ps1` | `.\scripts\verify_project.ps1` | `python main.py` / `.\scripts\docker_prod_3node.ps1` |
| Linux / macOS | `make build` | `make verify` / `make test-quick` | `python main.py` / `make mesh-up` |

Prod mesh explorers: `18180` / `18181` / `18182`. Bridge **OFF**. Full commands: [COMMANDS_REFERENCE](docs/COMMANDS_REFERENCE.md). Architecture: [ARCHITECTURE](docs/ARCHITECTURE.md).

## Documentation

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) · [`docs/adr/`](docs/adr/) · [`docs/evidence/`](docs/evidence/)
- [`docs/EVIDENCE_MATRIX.md`](docs/EVIDENCE_MATRIX.md) · [`docs/LIMITS.md`](docs/LIMITS.md)
- [`docs/ARCHIVE.md`](docs/ARCHIVE.md) — grant / diligence / HTP / audience map
- [`docs/FOR_EVERYONE.md`](docs/FOR_EVERYONE.md) · [RU](docs/FOR_EVERYONE_RU.md)

## License

**MIT** — [LICENSE](LICENSE) · © 2025–2026 Uladzimir Dabranski (D.U.P.) / DUP Labs  
[NOTICE](NOTICE) · [docs/IP_AND_ATTRIBUTION.md](docs/IP_AND_ATTRIBUTION.md) · [CITATION.cff](CITATION.cff)

Open source ≠ unowned. Clones must not present as the official DUP Protocol without attribution to the canonical repos.
