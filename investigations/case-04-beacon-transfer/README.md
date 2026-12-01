# Case 04 | Periodic HTTP and dummy transfer

A receiver records periodic requests and a dummy upload; R1 adds two lab-specific TCP content signatures after the R0 visibility gap.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../../README.md)

## Verified outcomes

- Six beacon requests approximately 5 seconds apart; 51-byte dummy file matches SHA-256 at both ends.
- R0: TCP/8081 flow visible; report describes missing HTTP and dedicated alerts.
- R1: both SIDs 9000040/9000041 rev 2 show 0/0/2 counters; logtest and live Wazuh 110103/110104.

## Evidence and analysis

### T01 — Periodic workload

![Periodic workload](evidence/T01-periodic-workload.png)

Receiver shows six numbered requests from .20 with timestamps from 03:56:59.406752 to 03:57:24.556639 UTC on Sep 24 (about 5 seconds apart).

### T02 — Receiver upload

![Receiver upload](evidence/T02-receiver-upload.png)

Receiver records an upload of 51 bytes from .20, saved to /tmp/soc-lab-received.bin under the C4-R0 run ID.

### T03 — File integrity

![File integrity](evidence/T03-file-integrity.png)

The report-embedded composite shows source and destination SHA-256 values matching, and both files are 51 bytes. This establishes dummy transfer integrity, not sensitive-data loss.

### T04 — R0 flow visibility

![R0 flow visibility](evidence/T04-r0-flow-visibility.png)

EVE flow output shows TCP/8081 on ens38 and ens39, with alerted:false in displayed records. The screenshot itself is flow evidence, not a PCAP dump or exhaustive HTTP search.

### T05 — Control baseline

![Control baseline](evidence/T05-control-baseline.png)

The initial counters for SID 9000040 and 9000041 are zero; this establishes the starting state for R1.

### T06 — R1 marker matches

![R1 marker matches](evidence/T06-r1-marker-matches.png)

Client shows two BEACON OK and two UPLOAD OK responses; EVE records two rev 2 beacon alerts and two rev 2 upload alerts.

### T07 — Control counts

![Control counts](evidence/T07-control-counts.png)

For both SIDs the recorded BEFORE/NEG/POS counts are 0/0/2. This supports the selected negative and positive controls, not a measured general false-positive rate.

### T08 — Beacon logtest

![Beacon logtest](evidence/T08-beacon-logtest.png)

Phase 3 selects Wazuh 110103, level 7, for the beacon marker. The decoded payload includes the controlled R1 request.

### T09 — Upload logtest

![Upload logtest](evidence/T09-upload-logtest.png)

Phase 3 selects Wazuh 110104, level 7; the displayed payload is explicitly SOC-LAB DUMMY DATA ONLY.

### T10 — Live SIEM matches

![Live SIEM matches](evidence/T10-live-siem-matches.png)

Manager at 04:57:12 and 04:57:26 UTC shows rules 110103/110104 with SIDs 9000040/9000041 respectively. These are later live matches, separate from logtest.

## Limitations

- T04 is EVE flow evidence only; R0 PCAP GET/POST details and absent HTTP events are reported, not separately supplied as raw evidence.
- The URI markers cannot establish periodicity on their own; timing comes from T01.
- No real malware, external C2 or sensitive-data exfiltration was demonstrated.

[Detection matrix](../../detections/README.md)
