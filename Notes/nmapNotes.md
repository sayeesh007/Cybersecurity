# Nmap Notes

> Practice only on systems you own or are explicitly authorized to test.

## 1. Networking fundamentals

| Protocol | Purpose | Default port |
|---|---|---:|
| FTP | Transfer files | TCP 21 (data: TCP 20 in active mode) |
| SSH | Secure remote administration | TCP 22 |
| Telnet | Unencrypted remote administration | TCP 23 |
| RDP | Remote graphical desktop | TCP 3389 |
| SMTP | Send email | TCP 25 |
| SMTP submission | Submit email securely | TCP 587 |
| SMTPS | SMTP with implicit TLS | TCP 465 |
| POP3 | Download email | TCP 110 |
| POP3S | Secure POP3 | TCP 995 |
| IMAP | Synchronize email | TCP 143 |
| IMAPS | Secure IMAP | TCP 993 |
| DNS | Resolve names and IP addresses | UDP/TCP 53 |
| DHCP server/client | Automatic IP configuration | UDP 67/68 |
| HTTP | Web traffic | TCP 80 |
| HTTPS | Web traffic with TLS | TCP 443 |

### FTP

FTP uses a control connection and a separate data connection.

```bash
ftp <IP>
ls
get file.txt
put file.txt
bye
```

- **Active mode:** the server initiates the data connection.
- **Passive mode:** the client initiates both connections.
- Plain FTP does not encrypt credentials or data.
- Prefer SFTP or FTPS for production use.

### SSH

```bash
ssh username@<IP>
```

SSH provides encrypted remote login and command execution. It uses password or public-key authentication.

### RDP

RDP provides Windows remote graphical access on TCP 3389. Restrict it with a firewall or VPN and use Network Level Authentication.

### Email protocols

- **SMTP:** sends email.
- **POP3:** downloads messages and may remove them from the server.
- **IMAP:** synchronizes messages across devices and keeps the server copy.

### DNS

```bash
nslookup example.com
dig example.com
host example.com
```

Common DNS records:

| Record | Use |
|---|---|
| A | Hostname to IPv4 |
| AAAA | Hostname to IPv6 |
| CNAME | Alias |
| MX | Mail server |
| NS | Authoritative name server |
| TXT | Arbitrary text, verification or policy |
| PTR | IP address to hostname |

### DHCP – DORA

1. **Discover:** client searches for a DHCP server.
2. **Offer:** server offers an address and configuration.
3. **Request:** client requests the offered configuration.
4. **Acknowledge:** server confirms the lease.

---

## 2. Nmap basics

Nmap (**Network Mapper**) discovers hosts, open ports, services, versions, operating systems and network configuration.

```bash
nmap --version
sudo apt update
sudo apt install nmap -y
```

Nmap and Wireshark have different purposes:

| Tool | Purpose |
|---|---|
| Nmap | Host discovery, port and service scanning |
| Wireshark | Capture and analyze network packets |
| Netdiscover | Discover hosts on a local network |
| Zenmap | Graphical frontend for Nmap |
| Python-Nmap | Automate Nmap from Python |

Most scans below use `TARGET` as an IP address, hostname or network range.

---

## 3. Nmap scan types

| Scan | Option | Behavior |
|---|---|---|
| TCP Connect | `-sT` | Completes the TCP handshake |
| SYN/Half-open | `-sS` | Sends SYN and stops before ACK |
| UDP | `-sU` | Checks UDP ports |
| Null | `-sN` | Sends TCP packets with no flags |
| FIN | `-sF` | Sends TCP packets with FIN |
| Xmas | `-sX` | Sets FIN, PSH and URG |
| ACK | `-sA` | Tests firewall filtering, not reliably open ports |
| Idle/Zombie | `-sI ZOMBIE` | Uses a third-party host for indirect scanning |

```bash
nmap -sT TARGET
sudo nmap -sS TARGET
sudo nmap -sU TARGET
sudo nmap -sN TARGET
sudo nmap -sF TARGET
sudo nmap -sX TARGET
sudo nmap -sA TARGET
sudo nmap -sI ZOMBIE TARGET
```

### SYN scan

```text
Client -> SYN
Server -> SYN/ACK
Client -> RST
```

This is called a half-open scan because the full TCP handshake is not completed.

### Port states

| State | Meaning |
|---|---|
| Open | An application accepts connections |
| Closed | The port is reachable but no application is listening |
| Filtered | A firewall or filter prevents a reliable state |
| Open\|Filtered | Nmap cannot distinguish open from filtered |
| Closed\|Filtered | Nmap cannot distinguish closed from filtered |

---

## 4. Target selection and host discovery

### Basic targets

```bash
nmap 192.168.1.10
nmap example.com
nmap 192.168.1.1-50
nmap 192.168.1.0/24
```

A `/24` subnet contains 256 addresses.

### Fast, pingless and host-only scans

```bash
nmap -F TARGET                 # Scan fewer common ports
nmap -sn 192.168.1.0/24        # Host discovery only
nmap -Pn TARGET                # Skip host discovery
sudo nmap -PR -sn 192.168.1.0/24
```

ARP scanning is especially useful on a local Ethernet network. `-Pn` assumes targets are online and does not prove they are reachable.

### Input and exclusion lists

```bash
nmap -iL targets.txt
nmap -iR 10
nmap 192.168.1.0/24 --exclude 192.168.1.10
nmap 192.168.1.0/24 --excludefile exclude.txt
```

Do not use `-iR` or random-target scanning outside an explicitly authorized environment.

---

## 5. Port selection

```bash
nmap -p 22,80,443,3306 TARGET
nmap -p 1-1000 TARGET
nmap -p- TARGET
nmap -p http,https,ssh TARGET
nmap -F TARGET
nmap --top-ports 100 TARGET
nmap --port-ratio 0.5 TARGET
nmap --open TARGET
nmap -r TARGET
```

- `-p-` scans all 65,535 TCP ports.
- `--open` shows only open ports.
- `-r` scans ports sequentially instead of randomizing them.
- `--top-ports` scans the most common ports.
- `--port-ratio` selects ports above a frequency threshold.

### Timing

```bash
nmap -T3 TARGET
```

| Template | Name | Intended use |
|---|---|---|
| `-T0` | Paranoid | Very slow and evasive |
| `-T1` | Sneaky | Slow and evasive |
| `-T2` | Polite | Reduced resource usage |
| `-T3` | Normal | Nmap default |
| `-T4` | Aggressive | Fast local or robust networks |
| `-T5` | Insane | Very fast, less reliable |

Higher timing is faster but can reduce accuracy or overload systems.

### Port knocking

Port knocking uses an agreed sequence of connection attempts to trigger a firewall rule or service.

- It adds obscurity, not strong authentication.
- It does not replace encryption or access controls.

---

## 6. Service and operating system detection

### Service versions

```bash
nmap -sV TARGET
nmap -sV --version-light TARGET
nmap -sV --version-all TARGET
nmap -sV --version-trace TARGET
```

| Option | Effect |
|---|---|
| `--version-light` | Use fewer probes |
| default `-sV` | Balanced detection |
| `--version-all` | Try all probes |
| `--version-trace` | Display detection probe activity |

Example identified services:

| Port | Service | Example |
|---:|---|---|
| 22 | SSH | OpenSSH |
| 80 | HTTP | Apache or Nginx |
| 443 | HTTPS | Apache or Nginx |
| 445 | SMB | Microsoft SMB |
| 3306 | MySQL | MySQL server |

### Operating system detection

```bash
sudo nmap -O TARGET
sudo nmap -O --osscan-limit TARGET
sudo nmap -O --max-os-tries 2 TARGET
```

`-O` uses TCP/IP stack fingerprinting. OS detection is not always conclusive.

### SMB discovery

```bash
nmap -p 445 --script smb-os-discovery TARGET
```

This can reveal operating-system, computer-name or workgroup information.

---

## 7. Output formats

```bash
nmap -oN scan.txt TARGET
nmap -oX scan.xml TARGET
nmap -oG scan.gnmap TARGET
nmap -oS output.txt TARGET
nmap -oA report TARGET
```

| Format | Option | Purpose |
|---|---|---|
| Normal | `-oN` | Human-readable |
| XML | `-oX` | Structured, machine-readable |
| Grepable | `-oG` | Command-line parsing |
| Script kiddie | `-oS` | Humor-oriented format; avoid for reports |
| All formats | `-oA` | Creates `.nmap`, `.xml` and `.gnmap` files |

### Convert XML to HTML

```bash
xsltproc scan.xml -o scan.html
```

### Traceroute

```bash
nmap --traceroute TARGET
```

CSV can be produced by parsing XML or grepable output. A useful CSV includes IP, port, state and service.

---

## 8. Nmap Scripting Engine (NSE)

NSE scripts are Lua programs for discovery, enumeration, auditing and vulnerability assessment.

```bash
nmap --script-help default
nmap --script-help http-title
ls /usr/share/nmap/scripts/
sudo nmap --script-updatedb
```

### Script categories and examples

```bash
nmap -sC TARGET
nmap --script=default TARGET
nmap --script vuln TARGET
nmap --script http-title TARGET
nmap --script "http-*" TARGET
nmap --script "default and safe" TARGET
nmap --script "http-* and not intrusive" TARGET
nmap --script "default and not intrusive" TARGET
nmap --script ftp-brute -p 21 TARGET
```

| Category/option | Meaning |
|---|---|
| `safe` | Designed to minimize risk |
| `default` | Commonly useful scripts |
| `vuln` | Looks for vulnerabilities |
| `intrusive` | May affect or load the target |
| `exploit` | Attempts exploitation-related behavior |
| `auth` | Tests or bypasses authentication |
| `brute` | Performs authentication attempts |
| `malware` | Investigates malware-related indicators |

NSE Boolean operators:

| Operator | Meaning |
|---|---|
| `and` | Include scripts matching both conditions |
| `or` | Include scripts matching either condition |
| `not` | Exclude scripts matching a condition |

Script arguments use `--script-args`:

```bash
nmap --script SCRIPT_NAME --script-args ARG1=value,ARG2=value TARGET
```

Always inspect scripts before running intrusive, exploit, brute-force or denial-of-service related categories. Vulnerability results require validation.

---

## 9. Zenmap and Python-Nmap

### Python-Nmap

```bash
pip install python-nmap
```

```python
import nmap

scanner = nmap.PortScanner()
scanner.scan(hosts="192.168.1.10", arguments="-sV")

for host in scanner.all_hosts():
    print("Host:", host)

    for protocol in scanner[host].all_protocols():
        for port in scanner[host][protocol]:
            result = scanner[host][protocol][port]
            print(protocol, port, result["state"])
```

The `nmap` executable must also be installed.

### Zenmap

Zenmap is Nmap's graphical interface. It supports saved profiles, command generation, scan comparison and topology visualization.

---

## 10. Quick command sheet

| Task | Command |
|---|---|
| Basic scan | `nmap TARGET` |
| TCP Connect | `nmap -sT TARGET` |
| SYN | `sudo nmap -sS TARGET` |
| UDP | `sudo nmap -sU TARGET` |
| Null | `sudo nmap -sN TARGET` |
| FIN | `sudo nmap -sF TARGET` |
| Xmas | `sudo nmap -sX TARGET` |
| ACK | `sudo nmap -sA TARGET` |
| Idle | `sudo nmap -sI ZOMBIE TARGET` |
| Fast scan | `nmap -F TARGET` |
| All TCP ports | `nmap -p- TARGET` |
| Specific ports | `nmap -p 22,80,443 TARGET` |
| Host discovery | `nmap -sn NETWORK` |
| Skip discovery | `nmap -Pn TARGET` |
| Service detection | `nmap -sV TARGET` |
| OS detection | `sudo nmap -O TARGET` |
| Default scripts | `nmap -sC TARGET` |
| Vulnerability scripts | `nmap --script vuln TARGET` |
| Save all formats | `nmap -oA report TARGET` |
| Open ports only | `nmap --open TARGET` |
| Traceroute | `nmap --traceroute TARGET` |

---

## 11. Authorized lab practice

```bash
nmap --version
nmap 127.0.0.1
nmap -sV 127.0.0.1
sudo nmap -O 127.0.0.1
nmap -p 22,80,443 127.0.0.1
nmap -sn YOUR_AUTHORIZED_SUBNET
nmap -oA lab_report 127.0.0.1
nmap -sC 127.0.0.1
cat lab_report.nmap
nmap --help
```

Find the local subnet first:

```bash
ip addr
ip route
```

Do not run brute-force, DoS or exploit scripts without explicit authorization.

---

## 12. Interview revision

| Question | Answer |
|---|---|
| What is Nmap? | A network discovery and security auditing tool |
| What is port scanning? | Probing ports to identify their state |
| What is SYN scanning? | A half-open TCP scan using SYN responses |
| What is TCP Connect scanning? | A scan that completes the TCP handshake |
| What is UDP scanning? | A scan used to identify UDP service states |
| What is DNS? | A system that resolves names and IP addresses |
| What is DHCP? | A system that dynamically assigns IP configuration |
| What is DORA? | Discover, Offer, Request, Acknowledge |
| What is SSH? | Secure, encrypted remote administration |
| What is service detection? | Identifying services and versions with `-sV` |
| What is OS detection? | Identifying an OS using fingerprinting with `-O` |
| What is NSE? | Nmap Scripting Engine |
| What is Wireshark? | A network packet analyzer |
| What is a filtered port? | A port whose state cannot be determined because traffic is blocked or filtered |
| What is Zenmap? | Nmap's graphical interface |

## 13. Final memory cues

- FTP → files
- SSH → secure remote login
- Telnet → unencrypted remote login
- RDP → remote desktop
- SMTP → send email
- POP3 → download email
- IMAP → synchronize email
- DNS → names to addresses
- DHCP → automatic network configuration
- HTTP/HTTPS → web
- `-sS` → SYN scan
- `-sT` → TCP Connect
- `-sU` → UDP
- `-sV` → service version detection
- `-O` → OS detection
- `-sn` → host discovery
- `-Pn` → skip host discovery
- `-sC` → default scripts
- `-p-` → all TCP ports
- `-oA` → save normal, XML and grepable reports

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [NSE Usage](https://nmap.org/book/nse-usage.html)
- [NSE Script Categories](https://nmap.org/nsedoc/categories/)
- [Wireshark Documentation](https://www.wireshark.org/docs/)