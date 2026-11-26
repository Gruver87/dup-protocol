<p align="center">
  <a href="https://github.com/Gruver87">
    <img src="https://raw.githubusercontent.com/Gruver87/Gruver87/main/assets/card-dup-protocol.png" alt="dup-protocol — Hybrid Rust+Python L1 Industrial Pin" width="880" />
  </a>
</p>

# DUP Protocol — industrial pin (DUP Labs)

![DUP Protocol — industrial pin](docs/assets/repo-banner.svg)

**Brand:** [DUP Labs](docs/BRAND.md) · **DUP Protocol** · author Uladzimir Dabranski (D.U.P.).  
**Python orchestrates. Rust owns the hot path.** Local prod-profile L1 mesh with evidence you can re-run — **not** a launched public mainnet.  
Former name: Absolute Blockchain Ultimate Hybrid (same pin; repo renamed to [`dup-protocol`](https://github.com/Gruver87/dup-protocol)).

Canonical docs language is **English**. If GitHub shows a translation, open **View original**.

[![Release](https://img.shields.io/github/v/release/Gruver87/dup-protocol?include_prereleases&sort=semver&label=release)](https://github.com/Gruver87/dup-protocol/releases/tag/v1.3.1339-tip-v2-industrial)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Tests CI](https://github.com/Gruver87/dup-protocol/actions/workflows/test.yml/badge.svg?branch=master)](https://github.com/Gruver87/dup-protocol/actions/workflows/test.yml)
[![Docker CI](https://github.com/Gruver87/dup-protocol/actions/workflows/docker-prod-image.yml/badge.svg?branch=master)](https://github.com/Gruver87/dup-protocol/actions/workflows/docker-prod-image.yml)
[![Security checks](https://github.com/Gruver87/dup-protocol/actions/workflows/security-audit.yml/badge.svg?branch=master)](https://github.com/Gruver87/dup-protocol/actions/workflows/security-audit.yml)
[![Community health](https://img.shields.io/badge/community%20health-100%25-brightgreen)](https://github.com/Gruver87/dup-protocol#docs-map)

> **Industrial pin:** [`v1.3.1339-tip-v2-industrial`](https://github.com/Gruver87/dup-protocol/releases/tag/v1.3.1339-tip-v2-industrial) is historical **TCP+TLS** tip-v2 48h **PASS** ([`375d14f`](docs/evidence/runs/375d14f/)). Working-tip **rust-libp2p** STRICT 48h **PASS** (clean commit) is [`pin-libp2p-strict-48h`](docs/evidence/runs/pin-libp2p-strict-48h/) (2026-10-18–20, `c5ac635c`, `git_dirty=false`) · tag [`v1.3.1340-libp2p-industrial-mesh`](https://github.com/Gruver87/dup-protocol/releases/tag/v1.3.1340-libp2p-industrial-mesh). Phase 3–4 binder **READY**. External firm audit **still pending**. Not a public mainnet.  
> **Showcase:** [SHOWCASE](docs/SHOWCASE.md) · [FAQ](docs/FAQ.md) · [ONE_PAGER](docs/ONE_PAGER.md) / [RU](docs/ONE_PAGER_RU.md) · pin demo → [DEMO_RUNBOOK_PIN](docs/DEMO_RUNBOOK_PIN.md) · [FUND_AUDIT_PREP](docs/FUND_AUDIT_PREP.md) · [FUND_READINESS](docs/FUND_READINESS.md) · [VISION](docs/VISION.md) · [EVIDENCE_MATRIX](docs/EVIDENCE_MATRIX.md)

**Funds / ПВТ (pin):** [PVT_HTP_SHOW_PACK_RU](docs/PVT_HTP_SHOW_PACK_RU.md) · [FUND_AUDIT_PREP](docs/FUND_AUDIT_PREP.md) · [DILIGENCE_BRIEF](docs/DILIGENCE_BRIEF.md) · [ONE_PAGER_RU](docs/ONE_PAGER_RU.md) · [SHOWCASE](docs/SHOWCASE.md).  
**R&D sibling pack (not pin evidence):** [Exp SHOWCASE](https://github.com/Gruver87/dup-protocol-experimental/blob/main/docs/SHOWCASE.md).

**Sibling R&D (not this freeze):** [`dup-protocol-experimental`](https://github.com/Gruver87/dup-protocol-experimental) — Phases **1–5 closed** + STRICT packs. Working-tip pin mesh is **ADR 0020 rust-libp2p**; freeze tag soak is **TCP+TLS**. Experimental soaks are not pin evidence. Pin libp2p STRICT **2026-10-18–20** is **PASS** (`hard_fails=0`, `warn_lines=0`, pack [`pin-libp2p-strict-48h`](docs/evidence/runs/pin-libp2p-strict-48h/), git `c5ac635c` clean) · tagged [`v1.3.1340-libp2p-industrial-mesh`](https://github.com/Gruver87/dup-protocol/releases/tag/v1.3.1340-libp2p-industrial-mesh). Not public mainnet. Prior dirty window 2026-10-15–17 is archived under [`pin-libp2p-strict-48h-dirty-c1c281f`](docs/evidence/runs/pin-libp2p-strict-48h-dirty-c1c281f/). The 2026-10-08 window is **VOID** and the 2026-10-11 window stopped short after 44.2h (not PASS). Another soak is not required.

---

## Who this is for

| Audience | Start here |
|----------|------------|
| **First visit / recruiter / non-specialist** | [FOR_EVERYONE](docs/FOR_EVERYONE.md) · [RU](docs/FOR_EVERYONE_RU.md) |
| **External auditors / firms** | [AUDIT_ENGAGEMENT_BRIEF](docs/AUDIT_ENGAGEMENT_BRIEF.md) → [AUDIT_SCOPE](docs/AUDIT_SCOPE.md) → [EVIDENCE_MATRIX](docs/EVIDENCE_MATRIX.md) → `.\scripts\export_audit_pack.ps1` |
| **Grant officers / diligence / ПВТ** | [PVT_HTP_SHOW_PACK_RU](docs/PVT_HTP_SHOW_PACK_RU.md) · [FUND_AUDIT_PREP](docs/FUND_AUDIT_PREP.md) · [SHOWCASE](docs/SHOWCASE.md) · [FAQ](docs/FAQ.md) · [FUND_READINESS](docs/FUND_READINESS.md) · tip-v2 [375d14f](docs/evidence/runs/375d14f/) · libp2p [pin-libp2p-strict-48h](docs/evidence/runs/pin-libp2p-strict-48h/) · [MAINNET_GAP_ANALYSIS](docs/MAINNET_GAP_ANALYSIS.md) |
| **Architects / principals** | [VISION](docs/VISION.md) → [AT_A_GLANCE](docs/AT_A_GLANCE.md) → mermaid below → [docs/adr/](docs/adr/) (0001–0012, 0014–0022; 0013 unused) |
| **Operators** | [Start in 60 seconds](#start-in-60-seconds) · `.\scripts\verify_project.ps1` · dual pin+Exp `.\scripts\verify_dup_both.ps1 -Mode Standard` · prod mesh `.\scripts\docker_prod_3node.ps1` |

---

## Start in 60 seconds

```bash
git clone https://github.com/Gruver87/dup-protocol.git
cd dup-protocol
pip install -r requirements.txt && cp .env.example .env
```

| OS | Build native | Self-check | Run solo |
|----|--------------|------------|----------|
| **Linux / macOS** | `make build` | `make test-quick` | `python main.py` |
| **Windows** | `.\scripts\build_native.ps1` | `.\scripts\verify_project.ps1` | `python main.py` |

Explorer: http://localhost:8080 · Prod mesh (chain ID **778888**): `make mesh-up` or `.\scripts\docker_prod_3node.ps1`

---

## Why this repo is different

Most chain READMEs sell a roadmap. This one sells **reproducible evidence**.

1. **Claims map to artifacts** — every “PASS” links to a command or packed run under [`docs/evidence/`](docs/evidence/) / [`EVIDENCE_MATRIX`](docs/EVIDENCE_MATRIX.md).
2. **Fail-closed prod profile** — native crypto required, bridge **OFF** on live mesh, admin JWT + RPC API keys.
3. **Hybrid honesty** — Python owns orchestration; Rust (`abs_native`) owns crypto / satoshi state roots / Rocks / EVM kernels; gaps stay listed.

Not an investment product. **ABS** = in-repo tokenomics model (221M) — **not** a listed asset.

---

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
| rust-libp2p on this pin (ADR 0020) | **Working-tip** · Quick probe PASS · STRICT 48h **PASS** 2026-10-18–20 (clean `c5ac635c`) | [`pin-libp2p-strict-48h`](docs/evidence/runs/pin-libp2p-strict-48h/) · tag [`v1.3.1340-libp2p-industrial-mesh`](https://github.com/Gruver87/dup-protocol/releases/tag/v1.3.1340-libp2p-industrial-mesh) · not mainnet |
| Long-Range on this pin | **Lab code, prod switch off** | ADR 0017 Ed25519 lab. `feature_long_range=false` on prod and staging. Not BLS. Not a pin soak. |

**Jump:** [Architecture](#architecture) · [Layout](#repo-layout) · [Ops](#operator-cheatsheet) · [Docs](#docs-map) · [Contribute](CONTRIBUTING.md)

---

## Architecture

```mermaid
flowchart TB
  EX["Explorer / wallets"] --> API["REST + JSON-RPC"]
  API --> QF["QueryFacade · ADR 0011"]
  API --> MET["MetricsExporter · ADR 0015"]
  API --> ORCH["NodeOrchestrator"]
  ORCH --> SM["SecretManager · ADR 0015"]
  ORCH --> P2P["P2P libp2p/Noise · soft-refuse"]
  ORCH --> CONS["LMD-GHOST · TipSafety"]
  ORCH --> BC["Blockchain facade"]
  ORCH --> BR["BridgePort · ADR 0010 · OFF on mesh"]
  ORCH --> GEN["Genesis artifact · followers"]
  QF --> BC
  P2P --> SYNC["sync/ CatchUp · Fork · Solicit"]
  GEN -.->|shared JSON #0| BC
  SYNC --> BC
  BC --> SS["StateService · TxPipeline"]
  SS --> SP["StoragePort"]
  SP --> ROCKS[("RocksDB prod")]
  SS --> RUST["abs_native · satoshi state_root"]
  CONS --> RUST
  P2P --> RUST
```

| Plane | Owns | Notes |
|-------|------|-------|
| **Edge** | REST · JSON-RPC · Explorer | QueryFacade caps; no raw DB from handlers |
| **Orchestration** | `main.py` · consensus policy · secrets · shutdown | TipSafety enforce on prod |
| **Network** | rust-libp2p (ADR 0020) working-tip · TCP+TLS alternate | Soft-refuse; Noise mesh default; TCP+TLS via `docker_prod_3node_p2ptls.ps1` |
| **Domain** | CatchUp · Fork · StateService · StoragePort | No sockets inside services |
| **Native** | `native/abs_native/` (PyO3) | Crypto · satoshi roots · Rocks · EVM kernels |
| **Sprouts** | ADR 0016 profiles | Bridge, L2, shard, NFT, oracles, AI **off** on industrial mesh. Long-Range lab stays off prod. |

Full map + sequences: **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** · ADR index: **[docs/adr/](docs/adr/)** (0001–0012, 0014–0022; **0013 unused**) · sprouts: **[docs/sprouts/](docs/sprouts/)**

---

## Repo layout

```text
native/abs_native/   Rust crypto · Rocks · EVM kernels (PyO3)  ← Cargo.toml here
network/             rust-libp2p working tip + TCP+TLS alternate + dispatch
sync/                CatchUp Path A · ForkReconcile · SolicitHub
storage/             StoragePort · RocksDB adapter · open_storage
core/                Blockchain facade · StateService · TxPipeline
api/                 REST + JSON-RPC · QueryFacade (ADR 0011)
consensus/           LMD-GHOST + finality; long_range/ is lab-only (off on prod)
secret_mgmt/         SecretManagerPort (ADR 0015)
observability/       MetricsExporterPort · Prometheus (ADR 0015)
docs/adr/            boundaries 0001–0012, 0014–0022 (0013 unused)
docs/sprouts/        ADR 0016 profiles (App · Bridge · L2 · Shard · EVM)
docs/evidence/       packaged soak / phase runs
scripts/             gates · mesh · soak · DR
Makefile             make build | verify | verify-industrial | mesh-up
```

---

## Operator cheatsheet

| Action | Windows | Linux / macOS |
|--------|---------|---------------|
| **Verify whole project** | `.\scripts\verify_project.ps1` | `make verify` |
| Industrial (48h evidence) | `.\scripts\verify_project.ps1 -Mode Industrial` | `make verify-industrial` |
| Legacy self-check | `.\scripts\check_all.ps1` | `make test-quick` |
| Start mesh | `.\scripts\docker_prod_3node.ps1 -SkipBuild -KeepVolumes` | `make mesh-up` |
| Probe | `.\scripts\probe_prod_mesh.ps1` | same via `pwsh` |
| Libp2p 48h PASS | pack [`pin-libp2p-strict-48h`](docs/evidence/runs/pin-libp2p-strict-48h/) — do not start a soak | same |
| Industrial gate only | `python scripts/industrial_gate.py --min-soak-hours 48` | same |
| Audit zip | `.\scripts\export_audit_pack.ps1` | same |

| Mode | Chain ID | Notes |
|------|----------|-------|
| `python main.py` | 77777 | Local solo |
| `docker_devnet_*.ps1` | 77777 | Lab mesh |
| `docker_prod_3node` / `make mesh-up` | **778888** | Prod-profile; bridge **OFF** |

Do **not** mix local `main.py` with Docker on the same host ports. `verify-industrial` and `--min-soak-hours 48` read `pin-libp2p-strict-48h` first. `375d14f` is the TCP+TLS fallback. Neither command starts a soak.

| Node | Explorer |
|------|----------|
| mesh-1 | http://127.0.0.1:18180 |
| mesh-2 | http://127.0.0.1:18181 |
| mesh-3 | http://127.0.0.1:18182 |

**Fail-closed prod:** `ABS_REQUIRE_NATIVE_CRYPTO` · `JWT_ENFORCE_ADMIN` · `RPC_API_KEY_REQUIRED` · bridge OFF · `python scripts/prod_gate.py`

---

## Maturity (honest)

| Area | Level |
|------|-------|
| L1 core · REST/Explorer · TX/EVM on mesh · Rocks path | Hardened R&D / Proven |
| P2P under TCP+TLS session churn | Partial (soft-refuse yes; session churn open). Working-tip mesh is rust-libp2p, not this row. |
| Failover + tip-v2 48h soak | Proven (operator-local evidence) |
| Bridge / Lightning / Plasma / WASM / ZK / PQ | Ports or R&D only — **OFF** industrial mesh |
| Public mainnet | **Not launched** |

Quality gate: CI on `639c644` green. Full pytest **3204 passed** on 2026-10-18 (host Max). Daily bar is `check_all.ps1 -Mode Quick`, not that full count.

---

## Docs map

| Need | Open |
|------|------|
| Plain language (recruiter / first visit) | [FOR_EVERYONE](docs/FOR_EVERYONE.md) · [RU](docs/FOR_EVERYONE_RU.md) |
| Vision & honest scope | [VISION](docs/VISION.md) |
| Brand (DUP Labs / DUP Protocol) | [BRAND](docs/BRAND.md) |
| Proven vs not | [EVIDENCE_MATRIX](docs/EVIDENCE_MATRIX.md) |
| One-screen card | [AT_A_GLANCE](docs/AT_A_GLANCE.md) |
| Path to mainnet-v1 | [MAINNET_GAP_ANALYSIS](docs/MAINNET_GAP_ANALYSIS.md) |
| System design | [ARCHITECTURE](docs/ARCHITECTURE.md) |
| ADR boundaries | [docs/adr/](docs/adr/) |
| Auditor entry | [AUDIT_ENGAGEMENT_BRIEF](docs/AUDIT_ENGAGEMENT_BRIEF.md) · [AUDITS](docs/AUDITS.md) |
| Operator commands | [COMMANDS_REFERENCE](docs/COMMANDS_REFERENCE.md) · [ALL_COMMANDS](docs/ALL_COMMANDS.txt) |
| DR / industrial | [DISASTER_RECOVERY](docs/DISASTER_RECOVERY.md) · [INDUSTRIAL_HARDEN_RUNBOOK](docs/INDUSTRIAL_HARDEN_RUNBOOK.md) |
| Security / contribute | [SECURITY](SECURITY.md) · [CONTRIBUTING](CONTRIBUTING.md) · [SUPPORT](SUPPORT.md) |
| Cite this software | [CITATION.cff](CITATION.cff) |
| Releasing / hygiene | [RELEASING](docs/RELEASING.md) · [REPO_PROFESSIONAL](docs/REPO_PROFESSIONAL.md) |
| GitHub About paste | [REPO_PROFILE](.github/REPO_PROFILE.md) |

---

## Evidence snapshot

| When | What |
|------|------|
| Jul 19–21 | 48h soak **PASS** (float tip; historical) |
| Aug 2–4 | tip-v2 48h **FAIL** (historical only) |
| Aug 5–7 | tip-v2 48h **PASS** — [375d14f](docs/evidence/runs/375d14f/) |
| Aug 7 | Phase 3 **PASS** · Phase 4 binder **READY** |
| Aug 7 | Tag **`v1.3.1339-tip-v2-industrial`** — audit pin (TCP+TLS) |
| Oct 8 | libp2p window **VOID** (power-off) |
| Oct 11 | libp2p window stopped at 44.2h — **not PASS** |
| Oct 15–17 | rust-libp2p STRICT 48h **PASS** (dirty git `c1c281f`) — archived [pin-libp2p-strict-48h-dirty-c1c281f](docs/evidence/runs/pin-libp2p-strict-48h-dirty-c1c281f/) |
| Oct 18–20 | rust-libp2p STRICT 48h **PASS** (clean `c5ac635c`) — [pin-libp2p-strict-48h](docs/evidence/runs/pin-libp2p-strict-48h/) · tag [v1.3.1340-libp2p-industrial-mesh](https://github.com/Gruver87/dup-protocol/releases/tag/v1.3.1340-libp2p-industrial-mesh) |

Full ledger: [EVIDENCE_MATRIX](docs/EVIDENCE_MATRIX.md)

---

## Tokenomics (in-repo model)

| Param | Value |
|-------|-------|
| Symbol | **ABS** |
| Max supply | **221 000 000** |
| Founder (D.U.P.) | **17.4%** |

`runtime/tokenomics.py` · `GET /tokenomics` — **not** a listed token.

---

## Contribute

1. **Star** · **Watch → Releases**
2. Issues with evidence (`data/check_all.json`) — [CONTRIBUTING.md](CONTRIBUTING.md)
3. PRs to **`master`** (real process — no fake history)

## License

**MIT** — [LICENSE](LICENSE)  
Copyright © 2025–2026 **Uladzimir Dabranski (D.U.P.) / DUP Labs**

Attribution and brand (honest limits): [NOTICE](NOTICE) · [docs/IP_AND_ATTRIBUTION.md](docs/IP_AND_ATTRIBUTION.md) · cite [CITATION.cff](CITATION.cff)

Open source allows viewing, testing, and forking. It does **not** mean the work is unowned, or that a clone may be presented as the official DUP Protocol without attribution to the canonical repos.

---

*Author: ULADZIMIR DABRANSKI (D.U.P.) · Owner: [Gruver87](https://github.com/Gruver87) · Default branch: `master`*  
*Last update: **2026-10-20** — working-tip mesh is **rust-libp2p** (ADR 0020). Freeze tag `v1.3.1339-tip-v2-industrial` stays **TCP+TLS**. Libp2p STRICT clean-commit pack `pin-libp2p-strict-48h` is PASS (2026-10-18–20, `c5ac635c`); tag `v1.3.1340-libp2p-industrial-mesh` is cut. Long-Range lab code is on the pin; `feature_long_range` stays off on prod. External firm audit still pending. Not a launched public mainnet.*
