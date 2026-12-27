# Practical 03: Nmap Service Version Detection

## Objective
To learn how Nmap identifies services and their software versions.

## Target
My own Kali Linux virtual machine.

## Target IP
10.0.2.15

## Command Used
`sudo nmap -sV 10.0.2.15`

## Command Explanation
The `-sV` option enables service and version detection. Nmap probes detected open ports to identify the services and their versions.

## Actual Results
- Host status: Up
- Ports scanned: 1,000
- Filtered TCP ports: 1,000
- Port responses: No response
- Services identified: None
- Scan duration: 210.64 seconds

## Analysis
All 1,000 scanned TCP ports were reported as filtered. Since no open ports were identified, Nmap could not perform service version identification.

## Learning Outcome
Learned the purpose of Nmap service version detection and understood that service identification requires detectable open ports.

## Screenshot
05-nmap-service-version-detection.png

## Security Scope
The scan was performed against my own Kali Linux virtual machine.
