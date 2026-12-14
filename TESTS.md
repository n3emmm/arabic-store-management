# Verification record

[Overview](README.md) · [Test identifiers and browser output](evidence/verification.txt)

## Historical deployment evidence

On 14 December 2026 the isolated ARM64 regression run reported **96 tests in 4.707 seconds, OK**. This was a test database run. The following operational checks came from separate deployment records.

| Check | Recorded outcome |
| --- | --- |
| Reboot | Web service, Caddy, catalog, backup and push timers active. HTTPS returned 200. The later order watcher and bridge have separate runtime evidence. |
| Database | Integrity returned `ok`. The foreign-key check returned no violations. |
| iPhone | Push service returned 201 for a test. Receipt on the phone was confirmed separately. |
| Order monitoring | An empty scan returned zero visible and zero new orders. The bridge added zero alerts. |

A zero-order scan cannot verify a new-order notification, repeat suppression against a real order, or a production stock action. The revised alert categories await another iPhone check. No live service was contacted during this portfolio review.

## Fresh isolated verification · 14 December 2026

The private Catalog & Options candidate passed **96/96** on Linux x86-64 with Python 3.12.16. An initial run lacked the push test dependencies. After installation the full suite passed, then passed again with generic UI branding. Coverage includes variant rollback, repeated catalog refresh, conflicting mappings, pricing, reservation release, backup validation and encrypted push with a mocked transport.

The owner pricing check passed at 390 × 844 and 1366 × 768 in Chromium 141. It renders real HTML offline and submits form data to WSGI. Changing shipping from 2 to 3 JOD changed the customer total from 28 to 29 while goods stayed at 26 and gross profit stayed at 14. The separate screenshot fixture uses the original 2 JOD delivery. Its SQLite integrity and foreign-key checks passed.

## Reproduce

Anyone with this repository can verify the files from its root on Linux.

```sh
sha256sum -c evidence/SHA256SUMS
grep -c '^test_' evidence/verification.txt
```

The count should be 96. These commands verify the published material only. To rerun the application checks, use an authorized copy of the private candidate in a disposable directory with Python, Chromium and its test dependencies installed. Leave production environment settings unset.

```sh
python -m unittest discover -v
CHROMIUM_PATH="$(command -v chromium)" python check_owner_pricing_browser.py
```

The candidate does not contain the live order watcher, notice bridge, recovery override or final category changes. No end-to-end claim for those components follows from this suite.
