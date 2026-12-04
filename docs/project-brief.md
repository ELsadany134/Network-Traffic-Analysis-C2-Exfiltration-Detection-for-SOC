# Network Traffic Analysis & C2/Exfiltration Detection for SOC

**Program:** DEPI / Egypt Digital Pioneers
**Team:** 5 members
**Duration:** 4 weeks

## Goal

Build an initial **IDS prototype** that detects command-and-control (C2) and data exfiltration activity from network traffic, feeding a SOC workflow. If time allows, upgrade the prototype to an **IPS**.

## Stack

| Layer | Tool |
|---|---|
| Packet capture | Wireshark |
| Network analysis | Zeek |
| Signature-based detection | Suricata |
| SIEM / alerting | Wazuh |
| Local LLM | Ollama (`qwen2.5:1.5b`) |
| Threat mapping | MITRE ATT&CK |

## Lab Environment

- Single VirtualBox VM named **wazuh**
- Runs Wazuh 4.14.9 (manager, indexer, dashboard), Suricata, and Zeek
- Sniffs on interface `enp0s3`
- Resources: 1 vCPU (planned increase in VirtualBox), ~7.3 GB RAM
- `wazuh-indexer` start timeout raised to 900s via a systemd override

## Pipeline

```
Endpoint traffic --> Wireshark capture --> Zeek + Suricata
                                              |
                                  eve.json / conn, dns, http, ssl, notice logs
                                              |
                                           Wazuh
                                              |
                                  alerts --> Ollama (qwen2.5:1.5b)
```

## Status

**Done**
- Wazuh linked to an endpoint whose traffic is captured with Wireshark and fed to Zeek and Suricata
- Wazuh collects Suricata `eve.json` and Zeek `conn`, `dns`, `http`, `ssl`, and `notice` logs
- Custom Suricata rules for DNS tunneling, HTTP beaconing, and large outbound transfers, with Wazuh rules mapped to MITRE ATT&CK
- IPv6 (`fc00::/7`) added to Suricata `HOME_NET`
- Rules validated offline on a public NetSupport RAT capture (647 alerts)
- Ollama installed with `qwen2.5:1.5b`

**Open**
- Send Wazuh alerts to Ollama for mitigation suggestions (script or Wazuh integration)
- Prompt and structured JSON output for the LLM
- Optional: IPS upgrade
