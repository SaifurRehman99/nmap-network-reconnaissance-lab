# Practical 04: TCP SYN Scan

## Objective
To understand TCP SYN scanning using Nmap.

## Target
My own Kali Linux virtual machine.

## Target IP
10.0.2.15

## Command Used
`sudo nmap -sS -T4 10.0.2.15`

## Command Explanation
- `sudo`: Runs Nmap with elevated privileges.
- `-sS`: Performs a TCP SYN scan.
- `-T4`: Uses a faster timing profile.
- `10.0.2.15`: Target IP address.

## Actual Results
- Host status: Up
- Ports scanned: 1,000
- Filtered TCP ports: 1,000
- Port responses: No response
- Scan duration: 109.77 seconds

## Analysis
All scanned TCP ports were reported as filtered. Nmap did not receive responses to determine whether the ports were open or closed.

## Learning Outcome
Learned the purpose of TCP SYN scanning and how to interpret filtered port results.

## Screenshot
06-nmap-syn-scan.png

## Security Scope
The scan was performed against my own Kali Linux virtual machine.
