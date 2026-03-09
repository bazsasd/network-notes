# Subnetting

## CIDR Quick Reference

| CIDR | Subnet Mask | Hosts | Usable Hosts |
|------|-------------|-------|--------------|
| /8 | 255.0.0.0 | 16,777,216 | 16,777,214 |
| /16 | 255.255.0.0 | 65,536 | 65,534 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

## Private Address Ranges (RFC 1918)

| Range | CIDR | Usage |
|-------|------|-------|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | Large networks |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | Medium networks |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | Home/small office |

## Subnetting Formula

- Number of subnets: 2^n (n = borrowed bits)
- Hosts per subnet: 2^h - 2 (h = host bits)
- Usable = total - 2 (network + broadcast addresses)
