# Practical 10: Saving Nmap Scan Results

## Objective
To learn how to save Nmap scan results into a text file for future reference and documentation.

## Target
My own Kali Linux virtual machine.

## Target IP
`10.0.2.15`

## Command Used
```bash
nmap -sV --top-ports 20 -oN final-scan-results.txt 10.0.2.15
```

## Command Explanation
- `nmap`: Runs the Nmap network scanning tool.
- `-sV`: Enables service version detection.
- `--top-ports 20`: Scans the 20 most common TCP ports.
- `-oN`: Saves the scan output in normal human-readable text format.
- `final-scan-results.txt`: Name of the output file.
- `10.0.2.15`: Target IP address.

## Actual Results
- Host status: Up
- TCP ports scanned: 20
- Filtered ports: 20
- Open ports identified: 0
- Service versions identified: None
- Scan duration: 7.99 seconds
- Output file: `final-scan-results.txt`

## Analysis
Nmap successfully scanned the target and saved the results into a text file using the `-oN` option. All 20 scanned TCP ports were filtered, and no service versions could be identified.

Saving scan results makes it easier to review, compare and document network reconnaissance activities.

## Learning Outcome
Learned how to save Nmap scan results in normal text format and preserve scan information for future analysis.

## Screenshot
`12-nmap-saved-results.png`

## Security Scope
The scan was performed against my own Kali Linux virtual machine.
