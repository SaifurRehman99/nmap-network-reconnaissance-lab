# Practical 06: All-Port TCP Scanning

## Objective
To understand how Nmap scans TCP ports and handles scan timeouts.

## Target
My own Kali Linux virtual machine.

## Target IP
10.0.2.15

## Command Used
`sudo nmap -p 1-1000 -T4 --max-retries 1 --host-timeout 60s 10.0.2.15`

## Command Explanation
- `sudo`: Runs Nmap with elevated privileges.
- `-p 1-1000`: Scans TCP ports 1 through 1000.
- `-T4`: Uses faster timing.
- `--max-retries 1`: Limits probe retries.
- `--host-timeout 60s`: Sets a maximum scan time for the host.

## Actual Results
- Host status: Up
- Scan status: Timed out
- Result: Host skipped due to host timeout
- Scan duration: 64.04 seconds

## Analysis
Nmap detected the target host but could not complete the port scan within the configured timeout. The scan was stopped before complete port results could be obtained.

## Learning Outcome
Learned how to configure Nmap scan timing, limit retries and interpret host timeout messages.

## Screenshot
08-nmap-all-ports.png

## Security Scope
The scan was performed against my own Kali Linux virtual machine.
