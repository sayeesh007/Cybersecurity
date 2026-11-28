# Cisco Networking Revision Notes

## Core Definitions

These are high-frequency networking terms for active recall.

### Network

Two or more connected devices that exchange data and share resources across PAN, LAN, MAN, or WAN scopes.

### Bandwidth vs. Throughput

- **Bandwidth:** Maximum theoretical link capacity, measured in bits per second (bps).
- **Throughput:** Actual achieved transfer rate after accounting for overhead, congestion, and latency.

### Protocol vs. Standard

- **Protocol:** Rules for message formatting, addressing, timing, and delivery.
- **Standard:** An agreed specification that ensures cross-vendor interoperability.

### Encapsulation vs. De-encapsulation

- **Encapsulation:** Wrapping upper-layer data with headers and trailers down the stack:
  **Data → Segment/Datagram → Packet → Frame → Bits**
- **De-encapsulation:** Removing the wrapping headers and trailers in the reverse order on arrival.

### MAC Address

A 48-bit physical hardware identifier made up of an OUI plus a device-specific ID. It is used for local Data Link frame delivery on a LAN segment.

### IP Address

A logical Layer 3 address used to route packets end-to-end across networks. The **default gateway** is the router-interface IP address used to exit a local subnet.

### NAT vs. PAT

- **NAT:** Translates private IPv4 addresses to public IPv4 addresses.
- **PAT (NAT Overload):** Maps many internal hosts to one public IPv4 address using unique port numbers.

### ARP

**Address Resolution Protocol** resolves a known local IPv4 address to an unknown MAC address.

- Uses a broadcast request: `FF:FF:FF:FF:FF:FF`
- Receives a unicast reply
- Stores the mapping temporarily in the ARP table or ARP cache

### Broadcast Domain

All devices that receive a Layer 2 broadcast frame.

- Switches forward broadcasts within a LAN or VLAN.
- Routers block broadcasts and separate broadcast domains.

### Routing Table

A router lookup list that matches destination IP addresses to:

- Directly connected networks
- Static routes
- Dynamically learned remote routes
- A default route: `0.0.0.0/0`

### TCP vs. UDP

- **TCP:** Connection-oriented, uses a three-way handshake, reliability through ACKs and sequence numbers, and flow control.
- **UDP:** Connectionless, low-overhead, and best-effort.

### Port Number

A 16-bit endpoint identifier from `0–65535` that separates application sessions on a host.

| Port Range | Classification |
| --- | --- |
| `0–1023` | Well-known ports |
| `1024–49151` | Registered ports |
| `49152–65535` | Dynamic or ephemeral ports |

---

## Essential Rules and Exam Traps

### Media and Duplex

- **Copper (UTP):** Uses electrical signals; susceptible to EMI, RFI, and crosstalk.
- **Fiber:** Uses light; resistant to electromagnetic interference.
- **Full-duplex:** Sends and receives simultaneously.

### Wireless and Home Routers

- **2.4 GHz:** Longer range and better wall penetration, but more interference.
- **5 GHz and 6 GHz:** Higher throughput and less congestion, but shorter range.
- Always change default router administrator credentials.
- Enable strong Wi-Fi security, such as **WPA2 or WPA3**.

### Local vs. Remote Packet Forwarding

- **Local destination:** The host uses ARP to find the target device's MAC address.
- **Remote destination:** The host keeps the remote destination IP unchanged and uses ARP to find the default gateway's MAC address.
- Routers rewrite the Layer 2 frame at each hop while preserving the end-to-end IP addresses unless NAT is applied.

### Common Ports and Protocols

| Protocol | Port | Function |
| --- | --- | --- |
| HTTP | TCP 80 | Transfers unencrypted web content |
| HTTPS | TCP 443 | Transfers encrypted web content using TLS/SSL |
| DNS | 53 | Resolves names and IP addresses |
| SSH | TCP 22 | Provides encrypted remote command-line access |
| Telnet | TCP 23 | Provides unencrypted remote command-line access |
| FTP | TCP 20/21 | Transfers files |
| SMTP | TCP 25 or submission ports | Sends and relays email |
| POP3 | TCP 110 commonly | Downloads email to a client |
| IMAP | TCP 143 commonly | Synchronizes email folders on the server |

### Diagnostic Commands

| Command | Purpose |
| --- | --- |
| `ipconfig` / `ip addr` | Check local IPv4/IPv6 configuration |
| `ping` | Test ICMP reachability and round-trip time |
| `tracert` / `traceroute` | Map intermediate router hops |
| `nslookup` / `dig` | Test DNS resolution |
| `netstat` | List active connections and listening ports |

---

## Fast Contrast Matrix

| Pair | Key Distinction |
| --- | --- |
| Switch vs. Router | A switch forwards frames locally using a MAC table; a router routes packets across networks using an IP table and blocks broadcasts |
| TCP vs. UDP | TCP is reliable, ordered, and session-based; UDP is fast, connectionless, and low-overhead |
| SSH vs. Telnet | SSH uses port 22 and encrypts remote CLI sessions; Telnet uses port 23 and sends unencrypted text |
| SMTP vs. POP3 / IMAP | SMTP sends or routes email; POP3 downloads mail to a client; IMAP synchronizes folders across devices on the server |
| ping vs. tracert | ping checks end-to-end reachability and latency; tracert traces each intermediate router hop |