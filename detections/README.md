# Detection engineering | R0 to R1

The custom Suricata signatures fill observed R0 gaps, and Wazuh child rules classify alerts by exact signature ID.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../README.md)

## Verified outcomes

- Five custom R1 signatures and five Wazuh child rules have live matches.
- Each child rule has captured logtest output in its corresponding case.
- Case 2 and Case 4 use TCP fallback because HTTP events were absent in R0 evidence.

## Detection matrix

| Suricata SID / revision | Wazuh ID | Behavior | MITRE ATT&CK context | Validation |
|---|---|---|---|---|
| 9000001 / 1 | 86601 (built-in) | ICMP pipeline check | Not mapped | [Live end-to-end](../baseline/README.md) |
| 9000010 / 1 | 110100 (6) | SYN-rate observation | [T1046](https://attack.mitre.org/techniques/T1046/) context; not tool identification | [Positive, logtest, live; negative unverified](../investigations/case-01-recon-ssh/README.md) |
| 9000020 / 3 | 110101 (7) | Execution URI marker | Not mapped; fixed simulation | [0/+1, logtest, live](../investigations/case-02-http-marker/README.md) |
| 9000030 / 1 | 110102 (6) | SSH connection rate | [T1021.004](https://attack.mitre.org/techniques/T1021/004/) context only; auth requires endpoint logs | [0/+1, logtest, live](../investigations/case-03-ssh-auth/README.md) |
| 9000040 / 2 | 110103 (7) | Beacon URI marker | Not mapped; periodic lab workload | [0/+2, logtest, live](../investigations/case-04-beacon-transfer/README.md) |
| 9000041 / 2 | 110104 (7) | Dummy upload marker | Not mapped; dummy data only | [0/+2, logtest, live](../investigations/case-04-beacon-transfer/README.md) |
| 9000090 / 1 | — | Historical ICMP drop | Not mapped | [Reported; no current CAP](../ips/README.md) |

Case 3A endpoint failed/accepted auth is separate from SID 9000030. The source report associates failed auth with T1110.001 and authorized SSH with T1078/T1021.004; these are simulated behavior context, not evidence of malicious credential acquisition. No ATT&CK ID is assigned to the benign HTTP fixtures.

[Suricata rules](suricata/custom.rules) · [Wazuh XML](wazuh/soc-lab-suricata.xml) · [XML provenance](wazuh/README.md)

## Evidence and analysis

### D01 — Child rules in Manager

![Child rules in Manager](evidence/D01-child-rules-in-manager.png)

The captured local_rules.xml tail shows 110100 and 110101 mapping alert.signature_id to exact SID values under the suricata group.

### D02 — Rule syntax check

![Rule syntax check](evidence/D02-rule-syntax-check.png)

Suricata -T reports configuration successfully loaded after displaying the two Case 4 content rules. A warning for SID 9000030 notes SYN-only direction handling; this is not a live match test.

## Limitations

- Rules are transcribed from report excerpts, not full Manager or sensor exports.
- No local Suricata or Wazuh runtime retest was performed while packaging.
- Case-specific IPs and URI markers are not portable general-purpose detections.
