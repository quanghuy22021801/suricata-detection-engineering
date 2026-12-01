# Investigation index

| Case | Result |
|---|---|
| [01 — Recon and SSH](case-01-recon-ssh/README.md) | R0 anomaly only; R1 SYN-rate detection and SIEM match |
| [02 — HTTP marker](case-02-http-marker/README.md) | R0 parser gap; R1 content fallback, controls and live match |
| [03 — SSH authentication](case-03-ssh-auth/README.md) | 3A auth and rate detection; 3B blocked |
| [04 — Beacon and dummy transfer](case-04-beacon-transfer/README.md) | Six requests, 51-byte integrity check, two validated marker signatures |

Each README includes screenshot evidence in investigation order and a PDF technical brief. R0 baseline and R1 tuning are separate run windows.
