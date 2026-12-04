# e273-active-scales-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000231 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T13:57:17Z |
| Merkle root | `7c8157c1e97ef0aa0b74871a378309a0b16a9726a89cc6834d9c70519e25bf0b` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **ACTIVE_IDENTIFICATION_SCALES_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e273-active-scales-2026-11-25/`.

## Contents

- `E273_ACCEPTANCE_REGISTRY.json`
- `E273_EXTERNAL_REVIEW_STATUS.json`
- `E273_FINAL_REPORT.md`
- `E273_LIMITATIONS.md`
- `E273_MANIFEST.json`
- `E273_NEXT_RESEARCH_PLAN.md`
- `E273_OMEGA_SEAL.json`
- `E273_PREREGISTRATION.json`
- `E273_PREREGISTRATION_FREEZE.json`
- `E273_PUBLIC_SUMMARY.md`
- `E273_RUN_REPORT.json`
- `E273_SALT_REVEALED.json`
- `E273_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/gen0/candidates.json`
- `checkpoints/gen0/chain.json`
- `checkpoints/gen0/scores.json`
- `verify_e273_offline.py`
