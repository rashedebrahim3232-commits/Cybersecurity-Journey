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
## 4. Network Address & Broadcast Address 
- Network Address: Identifies a specific network.
- Broadcast Address: Used to send traffic to all device within a subnet.
- Usable Host Addresses: Addresses available for devices within a subnet.
### Example:
- Network: `192.168.1.0/24`
- First Host: `192.168.1.1`
- Last Host: `192.168.1.254`
- Broadcast: `192.168.1.255`
## 5. Subnetting
- Subnetting is the process of dividing a larger network into smaller logical networks.
### Main Benefits:
- Organizes network addressing.
- Reduces broadcast traffic within each subnet.
- Improves network management.
- Allows more efficient IP Address allocation.
## 6. Linux Practical Commands 
### Display Network Interface and IP Addresses
- `ip addr` : Displays network interfaces and their assigned IP addresses.
### Display the Routing Table 
- `ip route` : Displays routing information, including the default gateway.
### Check the Route to a Destination 
- `ip route get 8.8.8.8` : Shows which route and network interface the system uses to reach the destination IP Address.
## 7. Key Takeways
- IPv4 uses 32-bit addresses.
- Public and Private IP addresses serve different purposes.
- Subnet Masks separate network and host portions.
- CIDR notation represents the network prefix length.
- Subnetting divides networks into smaller logical networks.
- Linux provides commands to inspect IP configuration and routing information.

