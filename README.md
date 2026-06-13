# SOC Home Lab — SSH Brute Force Detection with Splunk

## Project Overview
Built a home Security Operations Center (SOC) environment to simulate 
and detect a real SSH brute-force attack using industry-standard tools. 
This project demonstrates log collection, SIEM configuration, threat 
detection, and alert engineering.

## Environment Setup
| Component | Tool |
|-----------|------|
| Host machine | macOS |
| Attacker VM | Kali Linux (VirtualBox) |
| SIEM | Splunk Enterprise (free version) |
| Log forwarding | rsyslog over UDP port 514 |

## Attack Simulated
Simulated an SSH brute-force attack using Hydra against the local Kali 
VM, attempting to crack the root password using the rockyou.txt wordlist.

```bash
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://127.0.0.1 -t 4
```

## What Happened
- Hydra generated repeated failed SSH login attempts against port 22
- Kali's rsyslog forwarded all auth logs to Splunk in real time over UDP
- Splunk indexed the events and made them searchable immediately
- 55 brute-force events were captured and identified in the SIEM

## Detection — Splunk SPL Query
