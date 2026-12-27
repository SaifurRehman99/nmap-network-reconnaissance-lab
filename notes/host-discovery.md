## Actual Scan Results

**Command executed:**

```bash
nmap -sn 10.0.2.0/24
```

**Scan summary:**
- Total IP addresses scanned: 256
- Active hosts reported: 3
- Scan duration: 7.25 seconds
- Nmap version: 7.991

**Discovered addresses:**

| IP Address | Status | MAC Vendor |
|---|---|---|
| 10.0.2.2 | Up | QEMU virtual NIC |
| 10.0.2.3 | Up | QEMU virtual NIC |
| 10.0.2.15 | Up | Not reported |

**Observations:**

- Three IP addresses responded during host discovery.
- The Kali VM uses the address 10.0.2.15.
- The other discovered addresses belong to the virtual networking environment.
- The scan used the `-sn` option, so it performed host discovery without a port scan.

**Conclusion:**

Successfully performed network host discovery using Nmap and identified three responsive addresses within the authorised virtual lab network.
