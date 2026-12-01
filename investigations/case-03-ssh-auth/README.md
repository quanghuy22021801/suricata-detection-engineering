# Case 03 | SSH authentication and connection rate

Case 3A compares endpoint authentication ground truth with a separate TCP/22 connection-rate retest. Case 3B is a blocked remote Windows SSH path.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../../README.md)

## Verified outcomes

- 3A: failed and accepted authentication from .40 and valid Ubuntu session verified.
- R1: SID 9000030 rev 1 → 110102 level 6; counts 0/0/1, logtest and live match.
- 3B: report describes remote TCP/22 timeout before authentication, despite local listener and firewall Allow.

## Evidence and analysis

### S01 — Authentication ground truth

![Authentication ground truth](evidence/S01-authentication-ground-truth.png)

Ubuntu journal records Failed password, then Accepted password and session opened from .40 (displayed local time 16:46). This establishes credential outcome.

### S02 — Authorized remote session

![Authorized remote session](evidence/S02-authorized-remote-session.png)

The session returns uid=1000 and hostname ubuntu-endpoint, then closes. This confirms Ubuntu access, not Windows access.

### S03 — Single connection control

![Single connection control](evidence/S03-single-connection-control.png)

A single TCP/22 probe succeeds; a TCP connection is not a password attempt.

### S04 — Connection burst control

![Connection burst control](evidence/S04-connection-burst-control.png)

Three TCP/22 probes succeed; these create the network-rate workload without SSH authentication.

### S05 — Threshold retest

![Threshold retest](evidence/S05-threshold-retest.png)

SID 9000030 count stays 0 after negative control and rises to 1 after positive control; EVE names it "not login failures".

### S06 — Rule logic validation

![Rule logic validation](evidence/S06-rule-logic-validation.png)

Logtest Phase 3 selects 110102, level 6, for the replayed network marker.

### S07 — Live SIEM match

![Live SIEM match](evidence/S07-live-siem-match.png)

Manager at 10:30:39 UTC on Sep 23 shows rule 110102/SID 9000030 from suricata-sensor. The network retest is separate from the authentication ground truth.

## Limitations

- The network signature counts SYNs, not login failures. Authentication and R1 network test are separate runs.
- 3B is reported PARTIAL/BLOCKED; no screenshot or Windows OpenSSH session artifact is supplied. No successful lateral movement claimed.
- Both victims share the victim segment; same-segment traffic need not cross this sensor.

[Detection matrix](../../detections/README.md)
