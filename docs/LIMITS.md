# Границы

R&D archive. Not a public mainnet. Not a firm-audited product. Not a listed ABS.

## Maturity

| Area | Level |
|------|-------|
| L1 core · REST/Explorer · TX/EVM on mesh · Rocks path | Hardened R&D / Proven |
| P2P under TCP+TLS session churn | Partial (soft-refuse yes; session churn open). Working-tip mesh is rust-libp2p (ADR 0020). |
| Failover + tip-v2 48h soak | Proven (operator-local evidence packs) |
| Bridge / Lightning / Plasma / WASM / ZK / PQ | Ports or R&D only — **OFF** on industrial mesh |
| Long-Range | Lab code on pin; `feature_long_range=false` on prod/staging; not BLS; not a pin soak |
| Public mainnet | **Not launched** |

## Evidence rules

- Every **PASS** on the README maps to a pack path under [`evidence/`](evidence/) or CI artifact — see [EVIDENCE_MATRIX](EVIDENCE_MATRIX.md).
- CI green ≠ soak. `verify-industrial` / `--min-soak-hours 48` **read** existing packs; they do not start a new soak.
- Historical FAIL / VOID windows stay in the ledger (Aug tip-v2 FAIL; Oct libp2p VOID / 44.2h stop).
- Dirty-git libp2p PASS is archived separately from the clean `c5ac635c` pin.

## Prod fail-closed (operator)

`ABS_REQUIRE_NATIVE_CRYPTO` · `JWT_ENFORCE_ADMIN` · `RPC_API_KEY_REQUIRED` · bridge **OFF** · `python scripts/prod_gate.py`

Do **not** mix local `main.py` with Docker prod mesh on the same host ports.

## Gap to mainnet

[MAINNET_GAP_ANALYSIS](MAINNET_GAP_ANALYSIS.md).
