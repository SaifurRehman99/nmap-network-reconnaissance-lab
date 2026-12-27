# Practical 05: Specific TCP Port Scanning

## Objective
To learn how to scan selected TCP ports using Nmap.

## Target
My own Kali Linux virtual machine.

## Target IP
10.0.2.15

## Command Used
`nmap -p 22,80,443 10.0.2.15`

## Command Explanation
The `-p` option allows scanning specific ports instead of Nmap's default 1,000 ports.

- Port 22: SSH
- Port 80: HTTP
- Port 443: HTTPS

## Actual Results
| Port | Service | State |
|---|---|---|
| 22/tcp | SSH | Filtered |
| 80/tcp | HTTP | Filtered |
| 443/tcp | HTTPS | Filtered |

Scan duration: 3.73 seconds.

## Analysis
All three selected ports were reported as filtered. Nmap could not determine whether these ports were open or closed because it received no responses.

## Learning Outcome
Learned how to use the `-p` option to scan specific TCP ports and interpret their states.

## Screenshot
07-nmap-specific-port-scan.png

## Security Scope
The scan was performed against my own Kali Linux virtual machine.
