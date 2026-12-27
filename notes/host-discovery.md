# Practical 01: Nmap Host Discovery

## Objective
To identify active hosts on a local network using Nmap.

## Tool
Nmap on Kali Linux.

## Command Used

```bash
nmap -sn 10.0.2.0/24
```

## Command Explanation

- `nmap`: Starts the Nmap scanning tool.
- `-sn`: Performs host discovery without port scanning.
- `10.0.2.0/24`: Specifies the local network range.

## Results
The scan was performed to identify reachable hosts on the authorised virtual lab network.

Actual discovered hosts and scan output are documented in the accompanying screenshot.

## Learning Outcome
Learned how to perform basic network host discovery and interpret Nmap host availability results.

## Screenshot
`03-nmap-host-discovery.png`

## Security Scope
Scanning was limited to the authorised virtual lab network.
