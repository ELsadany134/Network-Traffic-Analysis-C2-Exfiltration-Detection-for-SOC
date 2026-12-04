# Network Traffic Analysis & C2/Exfiltration Detection for SOC

DEPI (Digital Egypt Pioneers Initiative) · Track: Incident Response · Team of 4 · 4 weeks

An IDS prototype that detects command-and-control (C2) and data exfiltration activity from network traffic, feeds the alerts into a SIEM, and maps them to MITRE ATT&CK. A local LLM (Ollama) is planned to suggest mitigations for each alert.

## Architecture

```
Endpoint traffic -> Raw logs / capture -> Zeek -> Suricata -> Wazuh SIEM -> Ollama (qwen2.5:1.5b) -> Results
```

| Layer | Tool |
|---|---|
| Packet capture / analysis | Wireshark |
| Network analysis | Zeek |
| Signature-based detection | Suricata 8.0.3 |
| SIEM / alerting | Wazuh 4.14.9 (manager, indexer, dashboard) |
| Local LLM | Ollama, `qwen2.5:1.5b` |
| Threat mapping | MITRE ATT&CK |

## Lab environment

- Single VirtualBox VM named `wazuh` (1 vCPU, ~7.3 GB RAM)
- Suricata sniffs on `enp0s3`; Wazuh collects Suricata `eve.json` and Zeek logs
- `HOME_NET` includes `fc00::/7` so IPv6 (ULA) traffic is covered

## Repository layout

```
README.md
suricata/local.rules        custom Suricata rules
suricata/suricata.yaml      Suricata config (HOME_NET with IPv6)
wazuh/local_rules.xml       Wazuh rules with MITRE mapping
docs/project-brief.md       project brief
```

## Detection rules

| Suricata sid | Wazuh rule | Detects | MITRE |
|---|---|---|---|
| 1000101 | 100300 | DNS tunneling (query name longer than 60 chars) | T1071.004, T1572 |
| 1000102 | 100301 | HTTP beaconing (10+ GET requests in 60 s to one destination) | T1071.001 |
| 1000103 | 100302 | Large outbound transfer (over 10 MB) | T1041, T1048 |
| ET signatures | 100303 | NetSupport RAT activity | T1219 |

All four rules were tested end to end (Suricata, Wazuh, MITRE tag).

## Validation on real malware traffic

The rules were run offline on a public ClickFix / NetSupport RAT capture (not included in this repo):

```
sudo suricata -c /etc/suricata/suricata.yaml -r <file>.pcap -k none -l /tmp/pcap-out
```

Result: 647 alerts, including 320 NetSupport Remote Admin check-ins (beaconing) and one hit from the custom DNS tunneling rule.

## Setup

1. Copy `suricata/local.rules` to `/var/lib/suricata/rules/local.rules` (the path set by `default-rule-path`).
2. Set `HOME_NET` in `suricata.yaml`, then test: `sudo suricata -T -c /etc/suricata/suricata.yaml`
3. Append `wazuh/local_rules.xml` to `/var/ossec/etc/rules/local_rules.xml` and test: `sudo /var/ossec/bin/wazuh-analysisd -t`
4. Restart: `sudo systemctl restart suricata wazuh-manager`

## Known limitations

- The beaconing rule counts requests; it does not measure timing regularity. Interval analysis on Zeek `conn.log` is a possible next step.
- Thresholds (60 chars, 10 requests, 10 MB) are starting points and need tuning to reduce false positives.

## Status

- Done: lab setup, Suricata and Zeek logs into Wazuh, custom C2 and exfiltration rules, MITRE mapping, IPv6 coverage
- In progress: sending Wazuh alerts to Ollama for mitigation suggestions
- Optional: IPS upgrade (inline mode with `drop` rules)
