# TCP/IP Cheatsheet

## Common Ports

| Port | Protocol | Service |
|------|----------|---------|
| 20/21 | TCP | FTP |
| 22 | TCP | SSH |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | UDP/TCP | DNS |
| 67/68 | UDP | DHCP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 143 | TCP | IMAP |
| 443 | TCP | HTTPS |
| 3306 | TCP | MySQL |
| 5432 | TCP | PostgreSQL |
| 6379 | TCP | Redis |
| 8080 | TCP | HTTP Alt |

## Useful Commands

### Linux networking
```bash
# Interface info
ip addr show
ip link show

# Routing table
ip route show
route -n

# Active connections
ss -tulpn
netstat -tulpn

# DNS lookup
dig google.com
nslookup google.com

# Trace route
traceroute 8.8.8.8
mtr 8.8.8.8

# Port scan (local)
nmap -sV localhost
nmap -p 1-65535 192.168.1.1
```

### Firewall (iptables)
```bash
# List rules
iptables -L -n -v

# Allow port 80
iptables -A INPUT -p tcp --dport 80 -j ACCEPT

# Block IP
iptables -A INPUT -s 192.168.1.100 -j DROP

# Save rules
iptables-save > /etc/iptables/rules.v4
```
