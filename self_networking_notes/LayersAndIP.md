# Networking Notes (Part 1)

## Topics Covered

1. OSI Model (7 Layers)
2. TCP/IP Model
3. IP Addressing (IPv4 & IPv6)

---

# 1. OSI Model (7 Layers)

**OSI** stands for **Open Systems Interconnection Model**.

It is a conceptual model that explains how data travels from one computer to another over a network.

Think of it like sending a parcel:

> Write → Pack → Transport → Unpack → Read

Similarly, network data passes through **7 layers**.

```
+----------------------+
| 7. Application       |
+----------------------+
| 6. Presentation      |
+----------------------+
| 5. Session           |
+----------------------+
| 4. Transport         |
+----------------------+
| 3. Network           |
+----------------------+
| 2. Data Link         |
+----------------------+
| 1. Physical          |
+----------------------+
```

* Sending: Top → Bottom
* Receiving: Bottom → Top

---

## Layer 1 – Physical Layer

### Purpose

Transmits raw bits over the physical medium.

### Responsible For

* Electrical signals
* Optical signals
* Radio waves
* Ethernet cables
* Fiber optics
* Connectors

### Devices

* Hub
* Repeater
* Cable

### Data Unit

**Bits**

### Example

LAN cable carrying electrical signals.

---

## Layer 2 – Data Link Layer

### Purpose

Transfers data between devices on the same network.

### Responsible For

* MAC Address
* Error Detection
* Framing

### Devices

* Switch
* NIC (Network Interface Card)

### Protocols

* Ethernet
* Wi-Fi (802.11)

### Data Unit

**Frame**

### Example

Laptop communicating with a Wi-Fi router.

---

## Layer 3 – Network Layer

### Purpose

Routes packets between different networks.

### Responsible For

* IP Addressing
* Routing
* Packet Forwarding

### Devices

* Router
* Layer 3 Switch

### Protocols

* IPv4
* IPv6
* ICMP

### Data Unit

**Packet**

### Example

Sending data from Mumbai to London.

---

## Layer 4 – Transport Layer

### Purpose

Provides end-to-end communication.

### Responsible For

* Reliability
* Error Recovery
* Flow Control
* Port Numbers

### Protocols

#### TCP

* Reliable
* Connection Oriented

#### UDP

* Faster
* Connectionless

### Data Unit

**Segment**

### Example

* Banking → TCP
* Video Streaming → UDP

---

## Layer 5 – Session Layer

### Purpose

Creates and manages communication sessions.

### Responsible For

* Login sessions
* Session synchronization
* Session recovery

### Example

Remaining logged into Gmail.

---

## Layer 6 – Presentation Layer

### Purpose

Converts data into readable format.

### Responsible For

* Encryption
* Compression
* Encoding

### Examples

* HTTPS Encryption
* JPEG Compression
* UTF-8 Encoding

---

## Layer 7 – Application Layer

### Purpose

Provides network services directly to users.

### Protocols

* HTTP
* HTTPS
* FTP
* SMTP
* DNS
* SSH

### Applications

* Chrome
* Firefox
* Outlook
* Postman

---

## Memory Trick

**Please Do Not Throw Sausage Pizza Away**

| Layer | Name         |
| ----- | ------------ |
| 7     | Application  |
| 6     | Presentation |
| 5     | Session      |
| 4     | Transport    |
| 3     | Network      |
| 2     | Data Link    |
| 1     | Physical     |

---

## Practical Commands

### Show Network Interfaces

```bash
ip addr
```

### Show Routing Table

```bash
ip route
```

### Show MAC Address

```bash
ip link
```

### Test Connectivity

```bash
ping google.com
```

---

# 2. TCP/IP Model

The **TCP/IP Model** is the practical networking model used on the Internet.

Unlike OSI (7 Layers), TCP/IP has **4 Layers**.

```
OSI                  TCP/IP

Application      \
Presentation      > Application
Session          /

Transport  ------> Transport

Network    ------> Internet

Data Link  \
Physical    > Network Access
```

---

## Application Layer

Combines:

* OSI Layer 7
* OSI Layer 6
* OSI Layer 5

### Protocols

* HTTP
* HTTPS
* FTP
* DNS
* SMTP
* SSH

### Purpose

Provides services to end users.

---

## Transport Layer

### Protocols

* TCP
* UDP

### Purpose

Reliable or fast communication between applications.

---

## Internet Layer

### Responsible For

* IP Addressing
* Routing
* ICMP

### Protocols

* IPv4
* IPv6
* ICMP
* ARP

---

## Network Access Layer

Responsible for communication over physical networks.

### Examples

* Ethernet
* Wi-Fi
* MAC Address

---

## Why TCP/IP Is Used

* Internet Standard
* Practical
* Simpler than OSI
* Supported by every operating system

---

## Practical Commands

### Hostname

```bash
hostname
```

### Local IP

```bash
hostname -I
```

### Default Gateway

```bash
ip route
```

### Listening Ports

```bash
ss -tuln
```

---

# 3. IP Addressing (IPv4 & IPv6)

Every device connected to a network requires an **IP Address**.

Think of an IP Address as the **house address** of a computer.

Without it, data cannot reach the destination.

---

# IPv4

### Length

32 bits

### Format

```
192.168.1.10
```

Four octets separated by dots.

Each octet ranges from **0–255**.

Example:

```
172.16.10.5
```

Maximum addresses:

Approximately **4.3 Billion**

---

## IPv4 Classes

### Class A

Range:

```
1 – 126
```

Example

```
10.0.0.1
```

Used for very large networks.

---

### Class B

Range

```
128 – 191
```

Used for medium-sized organizations.

---

### Class C

Range

```
192 – 223
```

Used for small organizations.

---

## Private IPv4 Ranges

### Class A

```
10.0.0.0/8
```

### Class B

```
172.16.0.0 – 172.31.255.255
```

### Class C

```
192.168.0.0/16
```

Private IPs are **not accessible from the Internet**.

---

## Public IP

Assigned by an ISP.

Accessible from anywhere on the Internet.

Example

```
8.8.8.8
```

---

## Loopback Address

```
127.0.0.1
```

Represents the local computer.

Used for testing.

---

# IPv6

IPv6 was introduced because IPv4 addresses are running out.

### Length

128 bits

### Example

```
2001:db8::1
```

### Advantages

* Huge address space
* Better routing
* Built-in IPsec support
* Reduced need for NAT

---

## IPv4 vs IPv6

| IPv4                   | IPv6                      |
| ---------------------- | ------------------------- |
| 32-bit                 | 128-bit                   |
| Example: 192.168.1.1   | Example: 2001:db8::1      |
| ~4.3 Billion addresses | 340 undecillion addresses |

---

# Practical Commands

## Show All IP Addresses

```bash
ip addr
```

## Show Only IPv4

```bash
ip -4 addr
```

## Show Only IPv6

```bash
ip -6 addr
```

## Show Public IP

```bash
curl ifconfig.me
```

or

```bash
curl https://api.ipify.org
```

## DNS Lookup

```bash
nslookup google.com
```

or

```bash
dig google.com
```

## Show Routing Table

```bash
ip route
```

## Ping Localhost

```bash
ping 127.0.0.1
```

## Ping Another Device

```bash
ping <IP_ADDRESS>
```

---

# Quick Revision

## OSI Layers

1. Physical → Bits
2. Data Link → Frames + MAC
3. Network → Packets + IP
4. Transport → TCP/UDP
5. Session → Sessions
6. Presentation → Encryption & Compression
7. Application → HTTP, DNS, FTP

---

## TCP/IP Layers

1. Application
2. Transport
3. Internet
4. Network Access

---

## IPv4

* 32-bit
* Four Octets
* Example: `192.168.1.1`

---

## IPv6

* 128-bit
* Example: `2001:db8::1`

---

## Private IP Ranges

* `10.0.0.0/8`
* `172.16.0.0/12`
* `192.168.0.0/16`

---

## Loopback

```
127.0.0.1
```

