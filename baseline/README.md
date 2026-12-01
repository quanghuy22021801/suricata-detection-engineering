# Sensor baseline and SIEM ingestion

A dual-interface AF_PACKET sensor monitors a dedicated inspection path while Wazuh agents communicate on a separate management network.

[Technical brief (PDF)](technical-brief.pdf) | [Portfolio home](../README.md)

## Verified outcomes

- Suricata 7.0.3: configuration check passed and sensor services active.
- Tap mode forwards traffic through reciprocal ens38/ens39 interfaces.
- SID 9000001 → Wazuh 86601: exact embedded event timestamp and endpoints verified.

## Evidence and analysis

### B01 — Sensor readiness

![Sensor readiness](evidence/B01-sensor-readiness.png)

Suricata 7.0.3 reports configuration successfully loaded; all three queried services are active. HOME_NET contains 172.16.50.20 and .30; ens38 and ens39 use reciprocal tap/copy-iface.

### B02 — EVE collection

![EVE collection](evidence/B02-eve-collection.png)

The agent localfile uses JSON and /var/log/suricata/eve.json; the service is active. This establishes the configured collection path.

### B03 — Agent registration

![Agent registration](evidence/B03-agent-registration.png)

Manager lists sensor Agent 002 and Ubuntu Agent 001 as Active; Windows Agent 003 is Disconnected at this moment. Registration alone is not alert delivery.

### B04 — Local ICMP detection

![Local ICMP detection](evidence/B04-local-icmp-detection.png)

EVE shows SID 9000001 at 01:30:27.674156 UTC, .40 to .20, action allowed; adjacent SID 2100366 events are separate signatures.

### B05 — Manager end-to-end match

![Manager end-to-end match](evidence/B05-manager-end-to-end-match.png)

Wazuh rule 86601 contains agent 002, SID 9000001 and the same embedded event timestamp and endpoints; manager timestamp is 01:30:29.448 UTC. Confirms live sensor-to-manager delivery in tap mode.

## Limitations

- Windows agent was disconnected in the displayed readiness snapshot.
- The historical IPS test is not a new before/drop/rollback evidence set.
