# Review Day 2 - IP Addressing & Subnetting 
## 1. IPv4 Addressing
- IPv4 address consists of 32 bits.
- It is divided into 4 octets.
- Each octet ranges from 0 to 255.
- Example: `192.168.1.10`
## 2. Public IP & Private IP 
### Public IP Address
- Used to identify a network or device on the public internet.
- Must be globally routable.
- Usually assigned by an internet service provider.
### Private IP Address 
- Usable without local networks.
- Not directly routable over the Public internet.
- Commonly used for communication between devices inside a local network.
### Private IPv4 Ranges:
- Class A : `10.255.255.255 - 10.0.0.0`
- Class B : `172.31.255.255 - 172.16.0.0`
- Class C : `192.168.0.0 - 192.168.255.255`
## 3. Subnet Mask & CIDR 
- A Subnet Mask identifies which part of an IPv4 address represents the network and which part represents the host.
### Example: 
- IP Address: `192.168.1.10`
- Subnet Mask: `255.255.255.0`
- CIDR:           `/24`
1. Network portion: Identifies the network.
2. Host Portion: Identifies individual devices within the network.
3. CIDR: Represents the number of network bits.
## 4. 
