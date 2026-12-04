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

### 3.1 Prepare the VMs

| VM | Operating system | libvirt networks |
| --- | --- | --- |
| Web server | Ubuntu Server | `web-net` |
| DB server | Ubuntu Server | `db-net` |
| Firewall | OPNsense | `default` (WAN), `web-net` (OPT1), `db-net` (OPT2) |

See the [IP addressing table](#ip-addressing), [libvirt network definitions](configs/libvirt/), and Netplan configs for the [web VM](configs/web-server/netplan.yaml) and [DB VM](configs/db-server/netplan.yaml).

### 3.2 Web server

Clone the app once, or run `git pull --ff-only` in an existing checkout.

```bash
git clone https://github.com/mson14092006-afk/hotel-app.git
cd hotel-app
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

Set `DATABASE_URL` using [example.env](configs/web-server/example.env). Once PostgreSQL is reachable, load the app environment, run the migration, and use Gunicorn as the service command.

```bash
.venv/bin/flask --app 'app:create_app()' db upgrade
.venv/bin/gunicorn --bind 127.0.0.1:8000 'app:create_app()'
```

Enable [hotel.conf](configs/web-server/hotel.conf) in NGINX and run `sudo nginx -t && sudo systemctl reload nginx`. See [nginx.conf](configs/web-server/nginx.conf) for the main configuration.

### 3.3 PostgreSQL and UFW

Create the `hotel` role and database, then apply the repo settings.

| Component | Configuration |
| --- | --- |
| PostgreSQL listener | See [postgresql.conf settings](configs/db-server/postgressql.conf) |
| PostgreSQL authentication | See [pg_hba.conf](configs/db-server/pg_hba.conf) |
| DB firewall | See [UFW policy](configs/db-server/ufw.md) |

### 3.4 OPNsense

See the [interface assignments](configs/opnsense/interfaces.md) and [firewall rule screenshots](configs/opnsense/firewall.md). Clear **Block private networks** on the lab WAN to allow traffic from the host's private address.

| Interface | Source | Destination | Allow |
| --- | --- | --- | --- |
| WAN | `192.168.122.1` | `172.16.10.100:80` | TCP |
| OPT1 | `172.16.10.100` | `172.16.20.200` | ICMP Echo Request |
| OPT1 | `172.16.10.100` | `172.16.20.200:5432` | TCP |

### 3.5 Host route and HTTP test

- Route to the web subnet via the OPNsense WAN IP: `sudo ip route add 172.16.10.0/24 via <OPNsense-WAN-IP>`.
- Check HTTP: `curl -i http://172.16.10.100/`.

## 4. Troubleshooting Diary
