# e464-evg-bounded-memory-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** What a bounded memory keeps: eviction is a retention policy.

| | |
|---|---|
| OMEGA seal | OMEGA-000000802 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T19:21:04Z |
| Merkle root | `57e75dc630711d94f2489b99ce5561f698d3ba2a9e8d486fdd85d9fb54908039` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **BOUNDED_MEMORY_EVICTION_SUPPORTED** |
| Files | 22 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e464-evg-bounded-memory-2026-11-28/`.

## Contents

- `EVG_ACCEPTANCE_REGISTRY.json`
- `EVG_DEVIATIONS.json`
- `EVG_EXTERNAL_REVIEW_STATUS.json`
- `EVG_FINAL_REPORT.md`
- `EVG_LIMITATIONS.md`
- `EVG_MANIFEST.json`
- `EVG_NEXT_PLAN.md`
- `EVG_OMEGA_SEAL.json`
- `EVG_PILOT.json`
- `EVG_PREREGISTRATION.json`
- `EVG_PREREGISTRATION_FREEZE.json`
- `EVG_PUBKEY.pem`
- `EVG_PUBLIC_SUMMARY.md`
- `EVG_ROWS.json`
- `EVG_RUN_REPORT.json`
- `EVG_SIGNED_BODY.json`
- `EVG_VERIFICATION_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_evg_offline.py`
