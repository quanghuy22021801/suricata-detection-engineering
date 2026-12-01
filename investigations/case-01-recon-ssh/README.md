# Case 01 | Reconnaissance and authorized SSH

Baseline (R0) service discovery revealed a detection gap; R1 added an explicit SYN-rate observation.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../../README.md)

## Verified outcomes

- R0: TCP/22 open; authorized client session; network visibility and stream anomaly ingest observed.
- R1: SID 9000010 rev 1 → Wazuh 110100 level 6; logtest and live matches observed.
- Threshold: 10 SYN packets / 10 seconds by source.

## Evidence and analysis

### R01 — SSH prerequisite

![SSH prerequisite](evidence/R01-ssh-prerequisite.png)

Ubuntu ssh is active and listens on TCP/22 on IPv4 and IPv6.

### R02 — Service discovery

![Service discovery](evidence/R02-service-discovery.png)

Nmap reports TCP/22 open and 32 closed ports on .20; this is bounded service discovery, not evidence of a vulnerability.

### R03 — Authorized SSH session

![Authorized SSH session](evidence/R03-authorized-ssh-session.png)

The client returns uid=1000 and groups after SSH to .20; the password prompt does not expose the password.

### R04 — Packet visibility

![Packet visibility](evidence/R04-packet-visibility.png)

Victim-side tcpdump output shows TCP/22 handshakes and SSH identification strings between .40 and .20.

### R05 — R0 flow metadata

![R0 flow metadata](evidence/R05-r0-flow-metadata.png)

EVE output includes flow records for multiple destination ports and TCP/22; null app_proto/SID fields are not alerts.

### R06 — R0 detection gap

![R0 detection gap](evidence/R06-r0-detection-gap.png)

Manager rule 86601 carries SID 2210045 and 2210046 (stream invalid ACK anomalies). These prove ingest, not dedicated reconnaissance detection.

### R07 — R1 SYN-rate match

![R1 SYN-rate match](evidence/R07-r1-syn-rate-match.png)

EVE records SID 9000010 rev 1, allowed, .40 to .20:18 at 03:03:27 UTC on Sep 22. A SYN burst marker now fires.

### R08 — Rule logic validation

![Rule logic validation](evidence/R08-rule-logic-validation.png)

Logtest Phase 2 decodes JSON and Phase 3 selects 110100, level 6, for SID 9000010. This is rule logic verification, not live ingest.

### R09 — Live SIEM match

![Live SIEM match](evidence/R09-live-siem-match.png)

Manager alerts at 03:57:28 and 04:05:06 UTC show rule 110100/SID 9000010 from suricata-sensor. These are subsequent live matches, not the exact R07 event.

## Limitations

- No distinct below-threshold count screenshot is supplied for Case 1; do not claim a separately verified negative control.
- SSH payload is encrypted; client output supports authorized access, not an exploit or stolen credentials.
- Manager matches are from subsequent traffic, not the identical EVE record.

[Detection matrix](../../detections/README.md)
