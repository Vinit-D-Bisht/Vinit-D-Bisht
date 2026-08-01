# Networking Notes – Part 4

# Subnetting & CIDR

---

# What is Subnetting?

Subnetting is the process of dividing **one large network into multiple smaller networks (subnets).**

Instead of having one huge network with thousands of devices, we split it into smaller manageable networks.

Example:

```
Before

192.168.1.0/24

254 Hosts
       │
       ▼

One Big Network
```

After subnetting:

```
192.168.1.0/26
192.168.1.64/26
192.168.1.128/26
192.168.1.192/26

4 Smaller Networks
```

---

# Why Do We Use Subnetting?

Without subnetting:

* Huge broadcast traffic
* Poor performance
* Difficult management
* Less security

With subnetting:

✅ Better performance

✅ Smaller broadcast domains

✅ Better security

✅ Easier troubleshooting

✅ Efficient IP utilization

---

# What is a Subnet?

A subnet is simply a **smaller network created from a larger network.**

Example:

Original Network

```
192.168.1.0/24
```

After subnetting

```
192.168.1.0/26
192.168.1.64/26
192.168.1.128/26
192.168.1.192/26
```

Each subnet behaves like an independent network.

---

# IPv4 Address Structure

IPv4 Address

```
192.168.1.25
```

Internally

```
11000000
10101000
00000001
00011001
```

Total

```
32 Bits
```

---

# Network Portion vs Host Portion

Suppose

```
192.168.1.0/24
```

```
Network Bits        Host Bits

11111111.11111111.11111111.00000000
```

Network bits identify the network.

Host bits identify individual devices.

---

# What is a Subnet Mask?

A subnet mask tells the computer:

> Which part is Network?

> Which part is Host?

Example

```
255.255.255.0
```

Binary

```
11111111
11111111
11111111
00000000
```

First 24 bits

Network

Last 8 bits

Host

---

# CIDR

CIDR means

**Classless Inter-Domain Routing**

Instead of writing

```
255.255.255.0
```

We write

```
/24
```

Both mean exactly the same thing.

Example

```
192.168.1.0/24
```

means

```
Subnet Mask

255.255.255.0
```

---

# Common CIDR Values

| CIDR | Subnet Mask     |
| ---- | --------------- |
| /8   | 255.0.0.0       |
| /16  | 255.255.0.0     |
| /24  | 255.255.255.0   |
| /25  | 255.255.255.128 |
| /26  | 255.255.255.192 |
| /27  | 255.255.255.224 |
| /28  | 255.255.255.240 |
| /29  | 255.255.255.248 |
| /30  | 255.255.255.252 |
| /31  | 255.255.255.254 |
| /32  | 255.255.255.255 |

---

# Number of Hosts

Formula

```
2^(Host Bits) - 2
```

Why minus 2?

One address is Network Address.

One address is Broadcast Address.

---

Example

/24

Host Bits

```
8
```

Hosts

```
2^8 - 2

256 - 2

254 Hosts
```

---

# Examples

## /25

Host bits

```
7
```

Hosts

```
2^7 - 2

126
```

---

## /26

Host Bits

```
6
```

Hosts

```
64 - 2

62
```

---

## /27

```
32 Addresses

30 Hosts
```

---

## /28

```
16 Addresses

14 Hosts
```

---

## /29

```
8 Addresses

6 Hosts
```

---

## /30

```
4 Addresses

2 Hosts
```

Mostly used between routers.

---

# Finding Network Address

Suppose

```
IP

192.168.1.100

CIDR

/24
```

Network Address

```
192.168.1.0
```

Broadcast

```
192.168.1.255
```

Host Range

```
192.168.1.1

to

192.168.1.254
```

---

# Example 2

```
192.168.1.70/26
```

Subnet Size

```
64
```

Subnets

```
0

64

128

192
```

70 belongs to

```
64–127
```

Network

```
192.168.1.64
```

Broadcast

```
192.168.1.127
```

Host Range

```
65

to

126
```

---

# Shortcut

| CIDR | Block Size |
| ---- | ---------- |
| /25  | 128        |
| /26  | 64         |
| /27  | 32         |
| /28  | 16         |
| /29  | 8          |
| /30  | 4          |

---

# Broadcast Address

Broadcast means

"Send to everyone in the subnet."

Example

```
192.168.1.0/24

Broadcast

192.168.1.255
```

---

# Network Address

Represents the subnet itself.

Cannot be assigned to devices.

---

# Usable Host Range

Example

```
192.168.1.0/24
```

Network

```
192.168.1.0
```

Broadcast

```
192.168.1.255
```

Usable

```
192.168.1.1

to

192.168.1.254
```

---

# AWS Example

Suppose your VPC

```
10.0.0.0/16
```

Create Public Subnet

```
10.0.1.0/24
```

Create Private Subnet

```
10.0.2.0/24
```

Both belong to same VPC

But are different subnets.

---

# Practical Linux Commands

## Show IP

```bash
ip addr
```

---

## Show Routing Table

```bash
ip route
```

---

## Show Interface Details

```bash
ip link
```

---

## Show Network Calculator

Install

```bash
sudo apt install net-tools
sudo apt install sipcalc
```

Example

```bash
sipcalc 192.168.1.100/26
```

Shows

* Network
* Broadcast
* Host Range
* CIDR
* Mask

---

Another tool

```bash
ipcalc 192.168.1.100/26
```

If not installed

```bash
sudo apt install ipcalc
```

---

# Exam Questions

### What is subnetting?

Dividing one large network into multiple smaller networks.

---

### Why subnetting?

* Reduce broadcasts
* Better performance
* Better security
* Efficient IP usage

---

### Formula for hosts?

```
2^(Host Bits) - 2
```

---

### Difference between /24 and /26?

/24

254 Hosts

/26

62 Hosts

---

# Interview Questions

Q. What does /24 mean?

24 bits are Network bits.

---

Q. Why subtract 2?

One Network Address.

One Broadcast Address.

---

Q. Which subnet contains 192.168.1.70/26?

```
192.168.1.64/26
```

---

# Quick Revision

Subnetting

Split one network into many smaller networks.

CIDR

Short notation for subnet masks.

Example

```
/24

=

255.255.255.0
```

Hosts Formula

```
2^(Host Bits)-2
```

Most Common

| CIDR | Hosts |
| ---- | ----: |
| /24  |   254 |
| /25  |   126 |
| /26  |    62 |
| /27  |    30 |
| /28  |    14 |
| /29  |     6 |
| /30  |     2 |

