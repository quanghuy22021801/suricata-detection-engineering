# Case 02 | HTTP-to-process simulation

A controlled HTTP fixture exposes a health control and fixed execution marker; R0 lacked a parsed HTTP event.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../../README.md)

## Verified outcomes

- R0: application execution and packet visibility confirmed; app_proto=null/state=new, no dedicated alert in filtered evidence.
- R1: TCP content fallback SID 9000020 rev 3; negative delta 0, positive delta +1.
- Wazuh 110101 level 7: logtest and live match.

## Evidence and analysis

### H01 — Control and execution marker

![Control and execution marker](evidence/H01-control-and-execution-marker.png)

Client receives HTTP 200 and SOC-LAB OK from /health; /exec returns uid=1000. The latter is the controlled marker workload.

### H02 — Application ground truth

![Application ground truth](evidence/H02-application-ground-truth.png)

Fixture log shows the request from .40 and fixed /usr/bin/id argv with returncode 0 and stdout. The fixture is not an exploit.

### H03 — Dual-interface packet visibility

![Dual-interface packet visibility](evidence/H03-dual-interface-packet-visibility.png)

Both ens38 and ens39 tcpdump excerpts show /health and /exec requests and corresponding HTTP 200 responses on TCP/8080.

### H04 — R0 parser gap

![R0 parser gap](evidence/H04-r0-parser-gap.png)

EVE TCP/8080 flows show app_proto=null and state=new; filtered HTTP and alert queries return no lines in the captured run.

### H06 — Negative and positive counts

![Negative and positive counts](evidence/H06-negative-and-positive-counts.png)

SID 9000020 count stays at 1 after the negative control, then increases to 2 after the positive control. Delta: 0 and +1.

### H07 — R1 sensor alert

![R1 sensor alert](evidence/H07-r1-sensor-alert.png)

Two EVE records show SID 9000020 rev 3 on TCP/8080 with the execution-marker fallback signature.

### H08 — Rule logic validation

![Rule logic validation](evidence/H08-rule-logic-validation.png)

Logtest Phase 3 selects Wazuh rule 110101, level 7, for the replayed marker.

### H09 — Live SIEM match

![Live SIEM match](evidence/H09-live-siem-match.png)

Manager live output at 04:09:23 UTC on Sep 23 shows rule 110101 and SID 9000020 with .40 to .20.

## Limitations

- Fixed /usr/bin/id invocation is a simulation, not RCE, CVE exploitation or command injection.
- The TCP content rule is lab-specific and does not establish HTTP parser recovery.
- Negative control only covers the tested health request.

[Detection matrix](../../detections/README.md)
