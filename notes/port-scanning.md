# Practical 02: Basic TCP Port Scanning

## Objective
To identify TCP ports and understand their states using Nmap.

## Target
My own Kali Linux virtual machine.

## Target IP
10.0.2.15

## Command Used
`nmap 10.0.2.15`

## Command Explanation
Nmap scans the 1,000 most commonly used TCP ports by default.

## Actual Results
- Host status: Up
- Ports scanned: 1,000
- Filtered TCP ports: 1,000
- Port responses: No response
- Scan duration: 209.96 seconds

## Analysis
All scanned TCP ports were reported as filtered. This means Nmap could not determine whether the ports were open or closed because it received no responses to its probes.

## Learning Outcome
Learned how to perform a basic TCP port scan and interpret port states, including filtered ports.

## Screenshot
04-nmap-basic-port-scan.png

## Security Scope
The scan was performed against my own Kali Linux virtual machine.
