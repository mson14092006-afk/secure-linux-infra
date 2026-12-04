# Linux Server & Network Segmentation using OPNsense

## 1. Project Overview

This lab runs a hotel web application and its PostgreSQL database on separate Linux virtual machines. The web and database VMs attach to isolated libvirt networks. OPNsense acts as their default gateway and provides a point of control for traffic between the two subnets. NGINX serves HTTP on the web VM and proxies requests to the application on loopback.

## 2. Objectives

- Separate the web and database tiers into dedicated subnets.
- Route traffic between the subnets through OPNsense.
- Permit the web VM to reach PostgreSQL on TCP port 5432 and restrict access from other sources.
- Verify application connectivity and diagnose failures across routing, firewall, and database layers.

## 3. Network Architecture

### Network Topology

```mermaid
flowchart TB
    NAT["libvirt NAT · virbr0 · 192.168.122.0/24"]
    FW["OPNsense"]
    WEBNET["web-net · virbr6 · 172.16.10.0/24"]
    DBNET["db-net · virbr7 · 172.16.20.0/24"]
    WEB["Web VM · 172.16.10.100 · NGINX and hotel app"]
    DB["Database VM · 172.16.20.200 · PostgreSQL"]

    NAT ---|WAN · DHCP| FW
    FW ---|OPT1 · 172.16.10.1| WEBNET
    FW ---|OPT2 · 172.16.20.1| DBNET
    WEBNET --- WEB
    DBNET --- DB
```

[Linux Admin lab notes and screenshots on Notion](https://app.notion.com/p/Linux-Admin-41aa00c39f0e8039b42bf99ffc8b2467)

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

## 4. Technology Stack

| Component | Role |
| --- | --- |
| libvirt | Virtual machines, isolated networks, and NAT uplink |
| OPNsense | Routing and stateful firewall between network segments |
| Linux and Netplan | Server operating system and static IPv4 configuration |
| NGINX | HTTP reverse proxy for the hotel application |
| PostgreSQL | Application database with SCRAM-SHA-256 authentication |
| UFW | Host-based firewall on the database VM |

## 5. Implementation

### Virtual Network Configuration

Use the [libvirt network definitions](configs/libvirt/) to define and start `web-net` and `db-net`. Attach the web VM to `web-net` and the database VM to `db-net`. Give OPNsense one virtual NIC on each isolated network and a third NIC on `default`. If `default` already exists, verify it against [nat.xml](configs/libvirt/nat.xml) before reusing it.

### Web Server Deployment

1. Apply the [web Netplan configuration](configs/web-server/netplan.yaml) to assign `172.16.10.100/24` with gateway `172.16.10.1`. Confirm that the guest NIC name matches `enp1s0`.
2. Run the hotel application on `127.0.0.1:8000`. Use [example.env](configs/web-server/example.env) as a template and supply the database credentials in the application's runtime environment.
3. Configure NGINX with the [main configuration](configs/web-server/nginx.conf) and enable the [hotel site](configs/web-server/hotel.conf). The site listens on TCP port 80 and forwards requests to the local application. Validate the configuration with `sudo nginx -t` before reloading NGINX.

### Database Server Deployment

1. Apply the [database Netplan configuration](configs/db-server/netplan.yaml) to assign `172.16.20.200/24` with gateway `172.16.20.1`. Confirm that the guest NIC name matches `enp1s0`.
2. Create the `hotel` database and login role, and grant the role the privileges required by the application. Apply the [listener settings](configs/db-server/postgressql.conf) to the active `postgresql.conf` and apply the [client authentication rule](configs/db-server/pg_hba.conf) to the active `pg_hba.conf`. Check rule order because PostgreSQL uses the first matching entry.
3. Restart PostgreSQL to apply the listener settings, then apply the [database UFW policy](configs/db-server/ufw.md).

### OPNsense Configuration

Assign WAN, OPT1, and OPT2 as shown in the interface table. Configure DHCP on WAN and the static gateway addresses on OPT1 and OPT2. Add the Web-to-DB allow rule on OPT1, where web traffic enters OPNsense, and review broader rules for unintended cross-subnet access. Both lab subnets are directly connected to OPNsense.

## 6. Security Policies

### Network Firewall

The intended cross-subnet policy allows TCP traffic from `172.16.10.100/32` to `172.16.20.200:5432`. The stateful firewall allows replies to established connections. Other new cross-subnet connections should fall through to the default deny policy. Verify the active policy in OPNsense because the repository's firewall rules file contains no rule entries.

### Host-based Firewall

The database VM's UFW configuration denies incoming traffic by default, allows outgoing traffic, and permits incoming TCP port 5432 from `172.16.10.100/32`. View the [UFW commands and verification procedure](configs/db-server/ufw.md).

### Access Control

PostgreSQL listens on loopback and `172.16.20.200`. The supplied `pg_hba.conf` entry uses SCRAM-SHA-256 for the `hotel` role connecting to the `hotel` database from the web VM. The application listens on web VM loopback, and clients with access to the web subnet can reach NGINX on port 80.

## 7. Testing & Troubleshooting

### Connectivity Testing

| Run from | Command | Expected result |
| --- | --- | --- |
| Web VM | `ip route get 172.16.20.200` | Route via `172.16.10.1` with source `172.16.10.100` |
| Database VM | `ip route get 172.16.10.100` | Return route via `172.16.20.1` |
| Web VM | `psql -h 172.16.20.200 -p 5432 -U hotel -d hotel -c 'SELECT 1;'` | Query succeeds using the configured credentials |
| Web VM | `curl -i http://172.16.10.100/` | NGINX returns the application's HTTP response |

These are expected results for a deployed lab. This repository does not include test logs.

### Firewall Verification

- Check `sudo ufw status verbose` on the database VM for default incoming deny and the source-restricted TCP 5432 allow rule.
- With logging enabled on the relevant OPNsense rules, check the firewall log while opening a fresh PostgreSQL connection from the web VM.
- From another lab VM with a route to the database subnet, try `nc -vz -w 3 172.16.20.200 5432`. The connection should fail. Check the OPNsense log for the corresponding decision to distinguish a firewall block from a routing failure.

### Troubleshooting Cases

| Symptom | Checks |
| --- | --- |
| PostgreSQL connection times out | Check libvirt network attachments, both VM routes, the OPT1 rule order, and UFW. |
| PostgreSQL connection is refused | Check service status and run `sudo ss -ltnp` on the database VM to verify the listener on `172.16.20.200:5432`. |
| PostgreSQL rejects authentication | Check the database name, role, password, client source address, and the first matching `pg_hba.conf` entry. |
| NGINX returns HTTP 502 | Check whether the application is listening on `127.0.0.1:8000`, then review application and NGINX error logs. |

## 8. Future Improvements

- Create a dedicated management network for SSH and OPNsense administration.
- Enable HTTPS for NGINX and require TLS for application-to-database connections.
- Automate guest provisioning and firewall verification.
- Centralize firewall and service logs, and test PostgreSQL backup restoration.
