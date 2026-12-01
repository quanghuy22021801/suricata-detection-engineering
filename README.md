# Suricata Detection Engineering & Wazuh Integration

An isolated network detection lab built to validate sensor placement, identify visibility gaps and develop evidence-driven Suricata signatures mapped to Wazuh SIEM rules. Suricata 7.0.3 · AF_PACKET · EVE JSON · Wazuh · tcpdump · Linux/Windows.

![Lab architecture](architecture/topology.svg)

## Key achievements

- Deployed a dual-interface AF_PACKET sensor in tap mode with a separate management plane; verified a matching ICMP alert in EVE and Wazuh.
- Developed five custom R1 signatures and five corresponding Wazuh child rules (110100–110104); verified logtest and live Manager matches for all five.
- Investigated four controlled scenarios, identified R0 coverage gaps and validated TCP-content fallback for the missing HTTP parser events.
- Verified positive/negative counter deltas for four signatures across three scenarios; confirmed six periodic requests and a 51-byte dummy transfer with matching SHA-256.

## Featured investigations

| Case | Verified result |
|---|---|
| [01 — Recon & SSH](investigations/case-01-recon-ssh/README.md) | R1 SYN-rate alert; live 110100 |
| [02 — HTTP marker](investigations/case-02-http-marker/README.md) | Negative +0, positive +1; live 110101 |
| [03 — SSH authentication](investigations/case-03-ssh-auth/README.md) | Endpoint auth + network rate; live 110102; Windows path blocked |
| [04 — Beacon & transfer](investigations/case-04-beacon-transfer/README.md) | 6 requests, matching file hash; live 110103/110104 |

## Technical review

[Architecture](architecture/README.md) · [Baseline](baseline/README.md) · [Detection matrix and rules](detections/README.md) · [Configuration excerpts](config/README.md) · [Evidence register](evidence/README.md) · [IPS history](ips/README.md)

## Scope

All workloads were controlled lab simulations. The published evidence supports IDS monitoring and SIEM classification, not a real RCE, malware C2 or sensitive-data exfiltration. IPS drop/rollback is historical and lacks a new evidence set; Case 3B remains blocked. Raw PCAP/EVE exports are not included in the supplied report.
