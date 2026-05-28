# The Tripwire: Custom IDS Signatures

## Overview
This repository contains custom intrusion detection signatures developed to monitor and secure a web server environment. As part of my Cybersecurity Foundations training, I implemented Suricata rules to detect unauthorized network reconnaissance and malicious application-layer attacks.

## Environment Architecture
- **Sensor**: Suricata IDS running in a Docker container.
- **Target**: Nginx web server container.
- **Network**: Isolated Docker network (`ids_net`) ensuring traffic visibility.

## Implemented Signatures

### 1. ICMP Ping Detection
- **Purpose**: Detects basic network reconnaissance (Ping Sweeps).
- **Rule**: `alert icmp any any -> 172.90.0.10 any (msg:"ICMP Ping Detected"; sid:1000001; rev:1;)`

### 2. Malware Scanner Detection
- **Purpose**: Identifies malicious application-layer traffic by searching for a specific hardcoded User-Agent string (`Ghost_Scanner_v1`).
- **Rule**: `alert tcp any any -> 172.90.0.10 80 (msg:"Ghost_Bear Malware Scanner Detected"; content:"Ghost_Scanner_v1"; sid:1000002; rev:1;)`

## Verification
Alerts are captured in `~/IDS_Lab/logs/fast.log`. Successful testing was performed by simulating attacks via a sidecar container to force traffic through the IDS interface.
