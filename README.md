*This project has been created as part of the 42 curriculum by kalhanaw.*

# **NetPractice — 42 Berlin**

## 🎯 Description

**NetPractice** is a networking project developed as part of the 42 Berlin curriculum. Through **10 progressive exercises**, students configure small-scale networks to make devices communicate correctly.

The project covers core networking concepts and builds real problem-solving skills by requiring you to fix broken network topologies — without step-by-step guidance.

### Skills Developed
- IP addressing and subnetting
- Subnet mask calculation (CIDR notation)
- Default gateway configuration
- Routing table management
- Understanding routers and switches
- Network troubleshooting
- OSI model layers

---

## 🌐 What is a Network?

A **computer network** is a set of interconnected devices that communicate by exchanging data packets. Networks can be:

| Type | Description | Examples |
|------|-------------|---------|
| **LAN** | Local Area Network — limited physical area | Home, office |
| **WAN** | Wide Area Network — spans large distances | The Internet |
| **Private** | Restricted access, local connectivity | Corporate intranet |
| **Public** | Global connectivity, managed by ISPs | Internet, public Wi-Fi |

---

## 📡 OSI & TCP/IP Models

TCP splits data into numbered segments, acknowledges each one, and retransmits any that are lost — making it reliable but slower than UDP, which sends without guarantees. Everything in NetPractice lives at **Layers 2 and 3**: switches forward frames by MAC address, routers forward packets by IP address.

| OSI Layer | TCP/IP Layer | Key Protocols | Relevance to NetPractice |
|-----------|--------------|---------------|--------------------------|
| 7 – Application | Application | HTTP, FTP, DNS | Data source/destination |
| 4 – Transport | Transport | **TCP**, UDP | Reliable delivery; TCP uses a 3-way handshake (SYN → SYN-ACK → ACK), port numbers, and retransmission to guarantee packets arrive in order |
| 3 – Network | Internet | **IP**, ICMP | Logical addressing & routing — where **routers** operate |
| 2 – Data Link | Network Access | Ethernet, MAC | Frame delivery within a LAN — where **switches** operate |
| 1 – Physical | Network Access | Cables, signals | Raw bit transmission |

---

## 🔢 IPv4 & Subnet Masks

### IPv4 Address Structure

An IPv4 address is a **32-bit number** split into four 8-bit octets (0–255):

```
192 . 168 . 1 . 100
 │     │    │    └── Host
 └─────┴────┴─────── Network
```

### Binary Representation

```
IP Address:   192.168.1.100
Binary:       11000000.10101000.00000001.01100100
```

### Subnet Masks & CIDR

A **subnet mask** determines which bits are the network vs. host portion:

```
IP Address:   192.168.1.100
Subnet Mask:  255.255.255.0   (/24)
Network:      192.168.1.0
Host range:   192.168.1.1 – 192.168.1.254
```

| CIDR | Subnet Mask | Total IPs | Usable IPs |
|------|-------------|-----------|------------|
| /30  | 255.255.255.252 | 4 | 2 |
| /29  | 255.255.255.248 | 8 | 6 |
| /28  | 255.255.255.240 | 16 | 14 |
| /27  | 255.255.255.224 | 32 | 30 |
| /26  | 255.255.255.192 | 64 | 62 |
| /25  | 255.255.255.128 | 128 | 126 |
| /24  | 255.255.255.0 | 256 | 254 |

### Reserved & Special IP Ranges

Not all IP addresses can be assigned to devices. Several ranges are permanently reserved by IANA for specific purposes:

| Range | CIDR | Purpose | Notes |
|-------|------|---------|-------|
| 10.0.0.0 – 10.255.255.255 | /8 | Private (Class A) | Large organizations / internal LANs |
| 172.16.0.0 – 172.31.255.255 | /12 | Private (Class B) | Medium-sized networks |
| 192.168.0.0 – 192.168.255.255 | /16 | Private (Class C) | Home routers / small networks |
| 127.0.0.0 – 127.255.255.255 | /8 | **Loopback** | Traffic stays on the local machine — never leaves the NIC |
| 169.254.0.0 – 169.254.255.255 | /16 | **Link-local (APIPA)** | Auto-assigned when no DHCP server is found |
| 0.0.0.0 – 0.255.255.255 | /8 | **"This" network** | Used as a source address before an IP is assigned |
| 224.0.0.0 – 239.255.255.255 | /4 | **Multicast** | One-to-many delivery; not assignable to hosts |
| 255.255.255.255 | /32 | **Limited broadcast** | Sends to all devices on the local network segment |

#### 🔁 Loopback (`127.0.0.0/8`) — explained

The most commonly used loopback address is **`127.0.0.1`**, often called `localhost`. When a program sends a packet to `127.0.0.1`, the OS intercepts it and loops it back to the same machine — it never touches the network hardware. This is used to:
- Test network software locally without a real network
- Allow services on the same host to communicate with each other
- Verify that the TCP/IP stack itself is working

The entire `127.0.0.0/8` block is reserved for this purpose, though `127.0.0.1` is the standard address used in practice.

---

## 🔌 Network Devices

### Switch — Layer 2 (Data Link)
- Connects devices **within the same network** (LAN)
- Forwards frames using **MAC addresses** — no IP configuration needed
- Cannot route between different networks

### Router — Layer 3 (Network)
- Connects **multiple different networks** together
- Reads **IP addresses** to forward packets between subnets
- Each interface has its own IP and must be on a unique subnet
- Maintains **routing tables**; a default route (`0.0.0.0/0`) forwards unmatched traffic (e.g. to the Internet)
- ⚠️ Router interfaces **cannot have overlapping IP ranges**

---

## 📚 Resources

### 🎥 Video Tutorials
- [Subnetting & Networking Practice — YouTube Playlist](https://www.youtube.com/watch?v=5WfiTHiU4x8&list=PLIhvC56v63IKrRHh3gvZZBAGvsvOhwrRF)

### 🧮 Practice Tools
- [Subnet IPv4 Calculator](https://subnetipv4.com/) — Practice your subnet range calculations

### 📖 Articles
- [Subnetting Made Easy — Medium](https://medium.com/@abidshafee/subnetting-made-easy-a-step-by-step-guide-8599fb235912)
- [What is TCP/IP? — GeeksforGeeks](https://www.geeksforgeeks.org/computer-networks/tcp-ip-model/)


</div>
