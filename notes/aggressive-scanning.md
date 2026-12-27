# Practical 09: Nmap Aggressive Scanning

## Objective
To perform aggressive scanning using Nmap and understand the information it attempts to collect.

## Target
My own Kali Linux virtual machine.

## Target IP
`10.0.2.15`

## Command Used
```bash
sudo nmap -A -T4 --top-ports 20 --max-retries 1 --host-timeout 90s 10.0.2.15
```

## Command Explanation
- `sudo`: Runs Nmap with administrator privileges.
- `-A`: Enables OS detection, version detection, script scanning and traceroute.
- `-T4`: Uses faster scan timing.
- `--top-ports 20`: Scans the 20 most common ports.
- `--max-retries 1`: Limits probe retries.
- `--host-timeout 90s`: Sets a maximum scan time for the host.

## Actual Results
- Host status: Up
- TCP ports scanned: 20
- Filtered ports: 20
- Open ports identified: 0
- Service versions identified: None
- OS identification: Inconclusive
- Network distance: 0 hops
- Scan duration: 8.76 seconds

## Analysis
Nmap successfully detected the target host. However, all 20 scanned TCP ports were filtered. No service versions could be identified. OS detection also remained inconclusive because multiple operating system fingerprints matched the host.

## Learning Outcome
Learned how to perform aggressive scanning and understand its different detection features. Also learned that filtered ports can limit the information Nmap collects.

## Screenshot
`11-nmap-aggressive-scan.png`

## Security Scope
The scan was performed against my own Kali Linux virtual machine.
