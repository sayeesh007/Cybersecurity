# Cisco Networking Basics

## Module 1: Communication in a Connected World

- **Network Types:** Networks connect devices to share data and resources. Common scopes include **Personal Area Networks (PAN)**, **Local Area Networks (LAN)** (single home/office/building), **Metropolitan Area Networks (MAN)** (city/campus scale), and **Wide Area Networks (WAN)** (large geographic areas, connecting LANs—such as the Internet).
- **Data Transmission:** Data moves across media using electrical signals (copper), light pulses (fiber), or radio waves (wireless). Transmission can be **simplex** (one-way), **half-duplex** (two-way, one direction at a time), or **full-duplex** (two-way simultaneously).
- **Bandwidth vs. Throughput:**
  - **Bandwidth:** The theoretical maximum capacity of a medium to carry data (measured in bits per second, such as Mbps or Gbps).
  - **Throughput:** The actual measured transfer rate of data over the network in a given timeframe—usually lower than bandwidth due to latency, overhead, congestion, and device limits.

## Module 2: Network Components, Types, and Connections

- **Clients and Servers:**
  - **Clients:** End devices (PCs, smartphones, laptops) that request information or services (such as web pages or email).
  - **Servers:** Hosts running software that provides resources, files, applications, or services to clients. Some hosts act as both in peer-to-peer setups.
- **Network Components:**
  - **End Devices:** Sources and destinations of messages on the network.
  - **Intermediary Devices:** Connect end devices and move data across the network—such as **switches** (connect devices within a LAN using MAC addresses), **routers** (route packets between different networks using IP addresses), and **wireless access points (APs)** / **firewalls**.
  - **Network Media:** Wired or wireless paths that carry signals between devices.
- **ISP Connectivity Options:** Internet Service Providers (ISPs) connect homes and organizations to the wider Internet using options such as **cable**, **DSL**, **fiber-optic** (FTTH/FTTx), **cellular/mobile broadband**, and **satellite**.

## Module 3: Wireless and Mobile Networks

- **Wireless Networks:** Use radio frequency (RF) waves instead of physical cables to connect devices. Common setups include **WLAN (Wireless LAN)** using access points/routers and **WPAN (Wireless Personal Area Network)** such as Bluetooth.
- **Key Wireless Considerations:** Range, physical obstructions (walls, metal), **interference** from other RF sources or overlapping channels, and **wireless security** (encryption and authentication protocols such as WPA2/WPA3).
- **Mobile Device Connectivity:** Mobile devices switch between cellular networks (4G LTE, 5G) and Wi-Fi networks, often using **tethering** or a **mobile hotspot** to share a cellular connection with nearby devices.

## Module 4: Build a Home Network

- **Home Network Basics:** A typical home network combines wired and wireless end devices connected to an all-in-one **integrated home router** (acting as router, switch, wireless AP, and firewall) linked to an ISP modem or gateway.
- **Network Technologies in the Home:** Common home connections include **Ethernet** (wired twisted-pair cabling for stability and speed), **Wi-Fi**, and specialized options such as **Powerline** (using home electrical wiring) or **MoCA** (using coaxial cable) where running Ethernet is impractical.
- **Wireless Standards:** IEEE 802.11 standards govern Wi-Fi generations across frequency bands (**2.4 GHz** for longer range/better wall penetration with more congestion; **5 GHz** and **6 GHz** for higher speeds and lower interference with shorter range).
- **Set Up a Home Router:**
  - Access the router's administrative interface via its default gateway IP address and log in.
  - Change default admin credentials immediately.
  - Configure **SSID** (network name), frequency bands, and strong wireless security/passphrase.
  - Check basic **WAN/LAN** and **DHCP** settings so connected devices receive IP addresses automatically.

### Quick Revision Comparison

| Concept | Key Takeaway |
| --- | --- |
| Bandwidth vs. Throughput | Bandwidth = max theoretical rate; Throughput = actual achieved transfer rate |
| Switch vs. Router | Switch connects devices inside a LAN; Router connects different networks together |
| 2.4 GHz vs. 5 GHz / 6 GHz Wi-Fi | 2.4 GHz = longer range, more interference; 5 GHz / 6 GHz = faster speeds, shorter range |

## Module 5: Communication Principles

- **Communication Protocols:** Rules that govern how messages are formatted, addressed, transmitted, and acknowledged between sender and receiver (covering message encoding, formatting, encapsulation, timing, and delivery options such as unicast, multicast, and broadcast).
- **Communication Standards:** Vendor-neutral specifications (maintained by bodies like IEEE, IETF, and ISO) that ensure hardware and software from different manufacturers interoperate reliably.
- **Network Communication Models:**
  - **TCP/IP Model:** Four practical layers—**Network Access** (or Link), **Internet**, **Transport**, and **Application**—mapped closely to real internet protocols.
  - **OSI Model:** Seven reference layers—**Physical**, **Data Link**, **Network**, **Transport**, **Session**, **Presentation**, and **Application**—used to standardize design, teaching, and troubleshooting.
- **Encapsulation & De-encapsulation:** Data moves down the stack as **Data** (Application) → **Segment/Datagram** (Transport) → **Packet** (Network) → **Frame** (Data Link) → **Bits** (Physical), and reverses on receipt.

## Module 6: Network Media

- **Network Media Types:** Physical and wireless paths that carry encoded signals from source to destination:
  - **Copper Cabling (such as UTP):** Transmits electrical pulses; inexpensive and common for LANs, but prone to **EMI (electromagnetic interference)**, **RFI (radio frequency interference)**, **crosstalk**, and distance limits.
  - **Fiber-Optic Cabling:** Transmits light pulses over glass or plastic cores; immune to EMI/RFI, supports high bandwidth and long distances, and is more costly and delicate to terminate.
  - **Wireless Media:** Transmits radio frequency (RF) waves through the air; offers mobility and flexibility, but faces signal attenuation, interference, and shared-medium security concerns.

## Module 7: The Access Layer

- **Encapsulation and the Ethernet Frame:** Data Link protocols package network-layer packets into **frames** with a **header** (containing source and destination **MAC addresses** for local delivery) and a **trailer** (such as **FCS / Frame Check Sequence** for error detection).
- **The Access Layer:** Handles moving frames across local network links using **Ethernet** (IEEE 802.3) and **MAC (Media Access Control)** addressing:
  - **MAC Addresses:** 48-bit (6-byte) physical addresses usually written in hexadecimal (first half = **OUI** / vendor identifier; second half = device-specific value).
  - **Switch Forwarding:** Switches learn source MAC addresses mapped to incoming switch ports in a **MAC address table** and forward unicast frames out only the matching port rather than flooding everything.

### Quick Revision Comparison

| Concept | Key Takeaway |
| --- | --- |
| TCP/IP vs. OSI | TCP/IP has 4 layers (practical internet suite); OSI has 7 layers (reference & troubleshooting model) |
| Copper vs. Fiber | Copper uses electrical signals (cheaper, shorter range, EMI-sensitive); Fiber uses light (faster/longer range, EMI-immune) |
| MAC vs. IP (in Access Layer) | MAC identifies local NIC hardware on the LAN segment; IP identifies logical source/destination networks |

## Module 12: Gateways to Other Networks

### Network Boundaries

- **Routers separate local networks (broadcast domains)** and serve as default gateways for hosts sending traffic outside their local subnet.
- Every router interface connects to a distinct network and must be assigned an IP address belonging to that network's subnet.
- When a host sends a packet to a remote destination IP, it forwards the Layer 2 frame to its default gateway's MAC address while keeping the destination IP address unchanged.

### Network Address Translation (NAT)

- **Purpose:** Translates internal private IPv4 addresses into public IPv4 addresses before traffic crosses the Internet, conserving public IPv4 address space and hiding internal addressing.
- The common private IPv4 address ranges (RFC 1918) are **10.0.0.0/8**, **172.16.0.0/12**, and **192.168.0.0/16**.
- **PAT (Port Address Translation / NAT Overload):** Allows many internal devices to share a single public IPv4 address simultaneously by tracking unique source port numbers in the NAT translation table.

## Module 13: The ARP Process

### MAC and IP Addressing Together

- **IP Address (Layer 3):** Logical end-to-end address used to route packets from the original source to the final destination across networks.
- **MAC Address (Layer 2):** Physical hardware address used only for hop-by-hop delivery within the local Ethernet network segment.

### How ARP Works

- **ARP (Address Resolution Protocol)** maps a known IPv4 address to an unknown MAC address on the same local network.
- **ARP Request:** Sent as a Layer 2 broadcast (`FF:FF:FF:FF:FF:FF`) asking "Who has IP X.X.X.X?" Every device on the local LAN receives it.
- **ARP Reply:** Sent as a unicast directly to the requester, containing the matching MAC address. The mapping is then stored temporarily in the ARP cache (ARP table).
- If the destination IP is on a remote network, the host uses ARP to find the MAC address of its default gateway—not the remote host.

### Broadcast Containment

- Switches flood Layer 2 broadcasts out all ports in the same VLAN/LAN except the incoming port.
- Routers do not forward Layer 2 broadcasts across interfaces, so each router interface terminates a separate broadcast domain and contains ARP and broadcast traffic.

## Module 14: Routing Between Networks

### The Need for Routing

- Switches forward frames locally using MAC tables, whereas routers examine destination IP addresses in Layer 3 packets to determine the best path between separate networks.
- At each router hop, the old Layer 2 frame header and trailer are removed and a new Layer 2 frame is encapsulated for the next link.
- The Layer 3 source and destination IP addresses remain unchanged unless NAT is applied.

### The Routing Table

- Routers match a destination IP address against network prefixes in their routing table:
  - **Directly Connected Networks:** Automatically added when an active router interface is configured with an IP address and subnet mask.
  - **Remote Networks:** Learned manually through static routes or automatically through dynamic routing protocols such as OSPF or EIGRP.
  - **Default Route (`0.0.0.0/0`):** The "gateway of last resort," used when no more specific route matches the destination IP.

### Creating a LAN (Inter-Network Setup)

- Assign each LAN a unique IP subnet.
- Connect each LAN switch to a separate router interface.
- Configure every router interface as the default gateway for the corresponding LAN and assign a matching IP address, subnet mask, and default gateway to each end host.

### Quick Revision Comparison

| Concept | Key Takeaway |
| --- | --- |
| ARP Request vs. ARP Reply | Request = Layer 2 broadcast (`FF:FF:FF:FF:FF:FF`); Reply = unicast |
| Switch vs. Router (Broadcasts) | Switch forwards broadcasts within the LAN; router blocks broadcasts and separates broadcast domains |
| Local vs. Remote Destination ARP | Local = ARP for destination host MAC; Remote = ARP for default gateway MAC |
| NAT vs. PAT | NAT maps private-to-public IPs; PAT (NAT Overload) maps multiple private IPs to one public IP using ports |

## Module 15: TCP and UDP

### Transport Layer Role

- Tracks individual conversations between applications on source and destination hosts.
- Segments application data and assigns source and destination port numbers.

### TCP (Transmission Control Protocol)

- **Connection-oriented:** Establishes a logical session using a three-way handshake (`SYN`, `SYN-ACK`, `ACK`) before sending data and terminates cleanly when finished.
- **Reliable delivery:** Uses sequence numbers to reorder out-of-order segments and acknowledgments (`ACKs`) to confirm delivery. It retransmits segments when acknowledgments are not received in time.
- **Flow control:** Uses windowing so a sender does not overwhelm a receiver's buffer.
- **Best for:** Web browsing, email, file transfers, and applications where accuracy and order matter more than low overhead.

### UDP (User Datagram Protocol)

- **Connectionless:** Sends datagrams without establishing a session, acknowledgments, or guaranteed delivery or ordering.
- **Low overhead and fast:** Uses a minimal header and has no retransmission delays.
- **Best for:** Real-time voice/video, live streaming, online gaming, and quick request/response lookups such as DNS.

### Port Numbers

- **Port numbers** are 16-bit numbers (`0–65535`) that identify specific applications or services on a host.
- **Well-Known Ports (`0–1023`):** Assigned to common server protocols:
  - HTTP `80`, HTTPS `443`, FTP `20/21`, SSH `22`, Telnet `23`, SMTP `25`, and DNS `53`.
- **Registered Ports (`1024–49151`):** Assigned to user or application processes.
- **Dynamic / Ephemeral Ports (`49152–65535`):** Dynamically chosen by clients as source ports for outgoing sessions.

## Module 16: Application Layer Services

### The Client-Server Relationship

- Clients initiate requests for data or services.
- Servers listen on known ports and respond with the requested resources or services.
- Network application services format and exchange data between applications, often using HTTP, DNS, DHCP, FTP, SSH, and email protocols.

### Domain Name System (DNS)

- DNS translates human-readable domain names such as `example.com` into numerical IP addresses (IPv4/IPv6) using a hierarchical system of name servers.

### Web Clients and Servers

- **HTTP (Hypertext Transfer Protocol):** Transfers web content between browsers and web servers, typically over TCP port `80`.
- **HTTPS:** Encrypts HTTP traffic using TLS/SSL, typically over TCP port `443`, for confidentiality and server authentication.

### FTP Clients and Servers

- **FTP (File Transfer Protocol):** Transfers files between client and server over TCP ports `20` and `21`.
- FTP is unencrypted by default; SFTP or FTPS add security.

### Virtual Terminals

- **SSH (Secure Shell):** Provides encrypted remote command-line access and authentication, typically over TCP port `22`. It is preferred over Telnet.
- **Telnet:** Provides remote command-line access with plain-text traffic over TCP port `23` and is insecure for production networks.

### Email and Messaging

- **SMTP (Simple Mail Transfer Protocol):** Sends outbound mail from a client to a mail server and relays mail between servers, typically over TCP port `25` or submission ports.
- **POP3 (Post Office Protocol v3):** Downloads email messages from a mail server to a client, often removing them from the server by default.
- **IMAP (Internet Message Access Protocol):** Synchronizes and manages email folders directly on the mail server across multiple devices.

## Module 17: Network Testing Utilities

### Troubleshooting Commands

- **`ipconfig` (Windows) / `ifconfig` or `ip addr` (Linux/macOS):** Displays local host IP configuration, including IPv4/IPv6 addresses, subnet masks, and default gateway.
- **`ping`:** Uses ICMP echo requests and echo replies to test Layer 3 reachability between hosts and measure round-trip time (RTT) and packet loss.
- **`tracert` (Windows) / `traceroute` (Linux/macOS):** Displays each router hop along the path from source to destination by incrementing TTL or hop limits.
- **`nslookup` / `dig`:** Queries DNS servers to resolve domain names to IP addresses and vice versa, or to diagnose name-resolution issues.
- **`netstat`:** Shows active network connections, listening ports, and protocol statistics on a host.

### Quick Revision Comparison

| Concept | Key Takeaway |
| --- | --- |
| TCP vs. UDP | TCP = connection-oriented, reliable, ordered, flow-controlled; UDP = connectionless, fast, low overhead, best-effort |
| SSH vs. Telnet | Both provide remote CLI access; SSH encrypts traffic (port 22), Telnet is unencrypted (port 23) |
| SMTP vs. POP3 / IMAP | SMTP sends/routes email; POP3 downloads mail (often locally), IMAP syncs mail on the server |
| ping vs. tracert | ping tests end-to-end reachability and latency; tracert maps intermediate router hops along the path |