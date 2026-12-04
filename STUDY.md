# e484-oel-joint-identification-2026-11-30

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Joint identification repairs the failure — and the hypothesis that did not hold is kept.

| | |
|---|---|
| OMEGA seal | OMEGA-000001023 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-30T14:42:06Z |
| Merkle root | `0bf50ce98ba2cc406fb6b62881960e7e0286666639643603448d2cacff0c3148` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **JOINT_IDENTIFICATION_PARTIAL** |
| Files | 13 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e484-oel-joint-identification-2026-11-30/`.

## Contents

- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `OEL4_ENGINE_FREEZE.json`
- `OEL4_FINAL_REPORT.md`
- `OEL4_LIMITATIONS.md`
- `OEL4_MEMORY_PUBKEY.hex`
- `OEL4_PREREGISTRATION.json`
- `OEL4_ROWS.json`
- `OEL4_RUN_REPORT.json`
- `SALTS.revealed.json`
- `entries/primary.json`
- `entries/replication.json`
- `verify_oel4_offline.py`
