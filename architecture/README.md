# Architecture

![Lab topology](topology.svg)

| Host | Management IP | Inspection IP / interface |
|---|---|---|
| Wazuh Manager | 10.10.10.10 | — |
| Ubuntu | 10.10.10.20 | 172.16.50.20 |
| Windows | 10.10.10.30 | 172.16.50.30 |
| Kali | 10.10.10.40 | 172.16.50.40 |
| Sensor | 10.10.10.50 (ens34) | ens38 / ens39 (no IP) |

Sensor runs AF_PACKET with reciprocal copy-iface in tap mode. EVE alerts are read by the sensor's Wazuh agent; Manager applies built-in or custom child rules. Endpoint logs supply ground truth independently of network metadata.

[Baseline evidence](../baseline/README.md) · [Config excerpts](../config/README.md)

[Technical brief (PDF)](technical-brief.pdf)
