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