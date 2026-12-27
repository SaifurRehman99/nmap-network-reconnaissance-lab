# Practical 07: UDP Port Scanning

## Objective
To understand UDP port scanning using Nmap and identify the status of common UDP ports.

## Target
My own Kali Linux virtual machine.

## Target IP
`10.0.2.15`

## Command Used
```bash
sudo nmap -sU -T4 --top-ports 10 --max-retries 1 --host-timeout 60s 10.0.2.15
```

## Command Explanation
- `sudo`: Runs Nmap with administrator privileges.
- `-sU`: Performs UDP scanning.
- `-T4`: Uses faster scan timing.
- `--top-ports 10`: Scans the 10 most common UDP ports.
- `--max-retries 1`: Limits probe retries.
- `--host-timeout 60s`: Sets a maximum scan time for the host.

## Actual Results
- Host status: Up
- Total UDP ports scanned: 10
- Closed ports: 10
- Open ports: 0
- Filtered ports: 0
- Scan duration: 3.07 seconds

### Port Results

| Port | Service | State |
|---|---|---|
| 53/udp | domain | Closed |
| 67/udp | dhcps | Closed |
| 123/udp | ntp | Closed |
| 135/udp | msrpc | Closed |
| 137/udp | netbios-ns | Closed |
| 138/udp | netbios-dgm | Closed |
| 161/udp | snmp | Closed |
| 445/udp | microsoft-ds | Closed |
| 631/udp | ipp | Closed |
| 1434/udp | ms-sql-m | Closed |

## Analysis
Nmap successfully detected the target host. All 10 scanned UDP ports were reported as closed, indicating that no UDP services were listening on these ports at the time of scanning.

## Learning Outcome
Learned how to perform UDP scans, identify common UDP services, and interpret closed UDP port states.

## Screenshot
`09-nmap-udp-scan.png`

## Security Scope
The scan was performed against my own Kali Linux virtual machine.
