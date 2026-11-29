# Network Security Lab

Hands-on enterprise firewall and network security lab built to develop Firewall Ops / Network Security Analyst skills: firewall policy, rule-base review, packet-capture troubleshooting, site-to-site and remote-access VPN, and SIEM log analysis.

## Lab design

```mermaid
flowchart TB
    INET((Internet)) --- NAT[VMware NAT<br/>192.168.68.0/24]
    NAT --- FW1[OPNsense FW1]
    NAT -.- FW2[FortiGate FW2<br/>planned]
    subgraph HQSITE[HQ site]
        FW1 --- HQ[HQ LAN<br/>10.10.10.0/24]
        FW1 --- DMZ[DMZ<br/>10.10.30.0/24]
        FW1 --- MGMT[Mgmt<br/>10.99.0.0/24]
        MGMT --- LAPTOP[Admin laptop<br/>10.99.0.1]
    end
    subgraph BRSITE[Branch site]
        FW2 --- BR[Branch LAN<br/>10.20.10.0/24]
    end
    FW1 -. IPsec site-to-site, planned .- FW2
```

## IP addressing plan

| Zone | VMware network | Subnet | Gateway | Notes |
|---|---|---|---|---|
| WAN | VMnet8 (NAT) | 192.168.68.0/24 | 192.168.68.2 | Upstream internet |
| HQ LAN | LAN segment `LAN-HQ` | 10.10.10.0/24 | 10.10.10.1 | Users and internal servers |
| DMZ | LAN segment `DMZ` | 10.10.30.0/24 | 10.10.30.1 | Public-facing services |
| Branch | LAN segment `Branch` | 10.20.10.0/24 | 10.20.10.1 | Remote site via IPsec |
| Mgmt | VMnet5 (host-only) | 10.99.0.0/24 | none | Out-of-band admin only |

Design choices:
- Inter-zone traffic must cross a firewall; HQ, DMZ and Branch are isolated LAN segments.
- Management is a dedicated network and is the only interface with GUI/SSH access.
- Non-overlapping RFC 1918 ranges, so site-to-site VPN routing works.
- Default deny on every internal interface; each rule documents its purpose.

## Build log

| Date | Milestone |
|---|---|
| 2026-11-25 | VMware Workstation Pro 26H1u1 installed (SHA-256 verified); lab networks created |
| 2026-11-25 | Wireshark and PuTTY set up; first ICMP capture exported as a sanitised 8-packet file |
| 2026-11-25 | OPNsense 26.7 ISO verified and installed; interfaces mapped to VM NICs by MAC address |
| 2026-11-27 | Initial setup: hostname, DNS-over-Unbound with DNSSEC, NTP, RFC 1918 blocking off on WAN for VPN |
| 2026-11-28 | Patched to 26.7.10 (20+ FreeBSD security advisories); VMware Tools plugin; HQ and DMZ interfaces |
| 2026-11-28 | Encrypted config backups and VM snapshots used as rollback points |

## Practices followed

- Every installer and ISO verified against the vendor's SHA-256 hash.
- Snapshot and encrypted config backup before each change.
- Raw captures, configs, logs and keys are excluded by `.gitignore`; only sanitised evidence is published.

## Roadmap

- [ ] Firewall rules, aliases and NAT for HQ and DMZ
- [ ] Ubuntu Server in HQ and DMZ; traffic tests with packet captures
- [ ] FortiGate-VM branch firewall and IPsec site-to-site VPN
- [ ] Remote-access VPN
- [ ] Rule-base review and cleanup exercise
- [ ] Splunk log ingestion and detection searches

## Author

Azeez Yusuf, Network Security in training. [LinkedIn](https://www.linkedin.com/in/azeez-yusuf-netsec/)
