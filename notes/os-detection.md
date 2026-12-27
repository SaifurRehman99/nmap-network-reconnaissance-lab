# Practical 08: Operating System Detection

## Objective
To attempt operating system identification using Nmap.

## Target
My own Kali Linux virtual machine.

## Target IP
`10.0.2.15`

## Command Used
```bash
sudo nmap -O --osscan-limit 10.0.2.15
```

## Command Explanation
- `sudo`: Runs Nmap with administrator privileges.
- `-O`: Enables operating system detection.
- `--osscan-limit`: Skips OS detection when Nmap considers the target unsuitable for fingerprinting.

## Actual Results
- Host status: Up
- TCP ports scanned: 1,000
- Port state: All 1,000 ports filtered (no-response)
- OS detection: Performed, but no operating system identified.
- Scan duration: 207.12 seconds.

## Analysis
Nmap detected that the target host was reachable. However, all 1,000 scanned TCP ports were filtered and did not respond. As a result, Nmap could not collect sufficient information to identify the operating system.

## Learning Outcome
Learned how to perform OS detection using Nmap and why filtered ports can prevent accurate operating system fingerprinting.

## Screenshot
`10-nmap-os-detection.png`

## Security Scope
The scan was performed against my own Kali Linux virtual machine.
