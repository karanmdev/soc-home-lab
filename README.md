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

index=* "Failed password for root" | stats count by host | where count > 10

This query identifies any host generating more than 10 failed root 
login attempts — a clear indicator of a brute-force attack.

## Screenshots

### 1. Splunk detection — stats table
![stats table](screenshots/stats-table.png)

### 2. Splunk visualization — bar chart
![bar chart](screenshots/bar-chart.png)

### 3. Raw log event — Failed password
![raw event](screenshots/raw-event.png)

### 4. Saved alert — Brute Force SSH Detection
![alert](screenshots/alert.png)

## Alert Rule
Created a real-time Splunk alert that triggers when more than 10 failed 
SSH login attempts are detected from the same host within a search window.
This mimics how a real SOC would configure automated threat detection.

## Key Skills Demonstrated
- SIEM setup and configuration (Splunk Enterprise)
- Log forwarding from Linux VM to SIEM (rsyslog over UDP)
- Attack simulation (Hydra brute-force)
- SPL (Splunk Search Processing Language) query writing
- Detection rule and alert engineering
- Blue Team / SOC analyst workflow

## Tools Used
- Splunk Enterprise (free tier)
- Kali Linux
- Hydra
- rsyslog
- SSH

## What I Learned
Configuring a SIEM from scratch taught me how log pipelines work 
end-to-end — from an attack generating events on a Linux system, 
through rsyslog forwarding, to indexed searchable data in Splunk. 
Writing the SPL detection query showed me how SOC analysts translate 
threat behaviour into concrete search logic. The biggest challenge was 
getting rsyslog and Splunk to communicate across the VM network, which 
gave me hands-on troubleshooting experience with real infrastructure.
