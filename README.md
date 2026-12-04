# Linux Server & Network Segmentation using OPNsense

## 1. Project Overview

## 2. Network Topology

![OPNsense network topology](docs/images/network-topology.svg)

### IP Addressing

| Segment | Subnet | Gateway | VM addressing |
| --- | --- | --- | --- |
| libvirt NAT (`default`) | `192.168.122.0/24` | `192.168.122.1` (libvirt) | OPNsense WAN via DHCP |
| Web (`web-net`) | `172.16.10.0/24` | `172.16.10.1` (OPT1) | Web VM `172.16.10.100/24` |
| Database (`db-net`) | `172.16.20.0/24` | `172.16.20.1` (OPT2) | Database VM `172.16.20.200/24` |

### Interface Assignment

| OPNsense interface | Virtual NIC | libvirt bridge | Role |
| --- | --- | --- | --- |
| WAN | `vtnet0` | `virbr0` | Uplink through libvirt NAT |
| OPT1 | `vtnet1` | `virbr6` | Web subnet gateway |
| OPT2 | `vtnet2` | `virbr7` | Database subnet gateway |

See the [OPNsense interface configuration](configs/opnsense/interfaces.md).

## 3. Implementation

## 4. Security Policies

### Network Firewall

OPNsense allows HTTP from the host to the web server, and allows ICMP Echo Requests and PostgreSQL traffic from the web server to the database server. See the [firewall rules and screenshots](configs/opnsense/firewall.md).

### Host-based Firewall

The database VM's UFW configuration denies incoming traffic by default, allows outgoing traffic, and permits incoming TCP port 5432 from `172.16.10.100/32`. View the [UFW commands and verification procedure](configs/db-server/ufw.md).

### Access Control

PostgreSQL listens on loopback and `172.16.20.200`. The supplied `pg_hba.conf` entry uses SCRAM-SHA-256 for the `hotel` role connecting to the `hotel` database from the web VM. The application listens on web VM loopback, and clients with access to the web subnet can reach NGINX on port 80.

## 5. Testing & Troubleshooting
