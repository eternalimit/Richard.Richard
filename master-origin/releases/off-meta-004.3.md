# MASTER.ORIGIN — OFF META 004.3

Public release record · 2026-12-07 · v0.4.3-rc.1

Edition 0 · HOLD. This record publishes bounded development evidence, not the private software or production certification.

## Artifact fingerprint

- Filename: MASTER_ORIGIN_OFF_META_004_3.zip
- Size: 578478 bytes
- SHA-256: 8d9268dfc9bf68114c485c627c7b1dd2d5063987bcc46486ad76e3ce828d8f91

## Scope and evidence

004.3 corrects a SQLite connection-lifecycle defect. Four targeted tests failed on 004.2 and passed on 004.3. The complete local regression suite passed 47/47 (exit 0). A separately authored black-box verifier observed zero unclosed-database warnings on 004.3 versus 15 on 004.2 and independently read the resulting backup. The archive checksum was reverified before this record was published.

The tests ran in the same execution environment; independent third-party reproduction has not occurred.

## Reproduction instructions

Authorized archive holders can compare its SHA-256 with the fingerprint above, extract it, enter off_meta_004_3, and run:

```sh
python -W always::ResourceWarning -m unittest discover -s tests -v
python evidence_004_3/blackbox.py .
```

Authoritative vocabulary acquisition and live model inference remain unverified. No production deployment, public source archive, or GitHub Releases asset is represented by this record.

© 2026 Richard Stein. All Rights Reserved.
