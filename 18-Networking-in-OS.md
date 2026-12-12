
# Networking in Operating Systems

## 1. How Does an OS Handle Networking?

An operating system provides networking functionality through its network stack, drivers, and network services.

## 2. Important Components

### Network Interface Card (NIC)
Connects a computer to a network.

### Network Driver
Allows the OS to communicate with the network hardware.

### TCP/IP Stack
Handles network communication protocols.

### Socket
Provides an endpoint for application network communication.

### Firewall
Controls network traffic based on security rules.

### Routing Table
Stores information used to select network paths.

## 3. Important Networking Concepts

- IP Address
- MAC Address
- DNS
- DHCP
- TCP
- UDP
- Port
- Socket
- Default Gateway
- Subnet Mask

## 4. TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable delivery | No delivery guarantee |
| Uses acknowledgements | No built-in acknowledgements |
| More overhead | Lower overhead |

## 5. Important Network Ports

| Port | Protocol/Service |
|---|---|
| 22 | SSH |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 25 | SMTP |
| 3389 | RDP |

## 6. Useful Linux Commands

ip addr
ip route
ping
traceroute
ss -tulnp
nslookup
dig
hostname

## 7. Useful Windows Commands

ipconfig
ipconfig /all
ping
tracert
nslookup
netstat -ano
arp -a
route print

## 8. Practical Troubleshooting Example

Problem: A computer cannot access the internet.

Steps:

1. Check network interface status.
2. Check IP configuration.
3. Ping the default gateway.
4. Test connectivity to a known external IP.
5. Check DNS resolution.
6. Inspect firewall and routing configuration.

## 9. Interview Questions

1. How does an OS handle network communication?
2. What is a NIC?
3. What is a network driver?
4. What is a socket?
5. Difference between TCP and UDP?
6. What is DNS?
7. What is DHCP?
8. How do you check listening ports?
9. How do you troubleshoot internet connectivity?

## Key Takeaway

The operating system manages network communication between applications, network interfaces, and remote systems.
