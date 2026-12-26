# SOC Home Lab

A small security monitoring lab on one laptop. Wazuh will collect logs from three endpoints, Suricata will watch the network, and simulated attacks will show what gets detected.

**Status: planned.** Configs, alerts and write-ups will be added as each part is built.

## Planned setup

| Machine | Role |
|---|---|
| Wazuh server (Docker) | Collects logs, runs rules, shows alerts |
| Windows host | Endpoint with Wazuh agent |
| Linux VM 1 | Endpoint with Wazuh agent |
| Linux VM 2 | Endpoint with Wazuh agent |

Suricata's network alerts will be sent to Wazuh.

## Planned detections

| Simulated attack | MITRE ATT&CK |
|---|---|
| Port scan | T1046 Network Service Discovery |
| SSH password brute force | T1110 Brute Force |
| New local user created | T1136 Create Account |

Each finished detection will get its own write-up: how the attack was run, which rule fired, what the alert looked like, and how to respond.

## Progress

- [ ] Wazuh server running
- [ ] Three agents reporting
- [ ] Suricata alerts reaching Wazuh
- [ ] Detections tested and written up

Attacks will be run only against machines in this lab.
