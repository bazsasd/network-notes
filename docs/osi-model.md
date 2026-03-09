# OSI Model

| Layer | Name | Protocol Examples | PDU |
|-------|------|-------------------|-----|
| 7 | Application | HTTP, FTP, DNS, SMTP | Data |
| 6 | Presentation | SSL/TLS, JPEG, ASCII | Data |
| 5 | Session | NetBIOS, RPC | Data |
| 4 | Transport | TCP, UDP | Segment/Datagram |
| 3 | Network | IP, ICMP, OSPF | Packet |
| 2 | Data Link | Ethernet, Wi-Fi, ARP | Frame |
| 1 | Physical | Cables, Hubs, Repeaters | Bits |

## Memory Aid

**A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing

## Key Concepts

### Layer 3 - Network
- IP addressing (IPv4/IPv6)
- Routing between networks
- TTL (Time to Live)

### Layer 4 - Transport
- **TCP**: Connection-oriented, reliable, ordered delivery
- **UDP**: Connectionless, fast, no guarantee

### Layer 7 - Application
- Where user-facing protocols live
- HTTP (80), HTTPS (443), SSH (22), FTP (21), DNS (53)
