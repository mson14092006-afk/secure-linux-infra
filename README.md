# Linux Server & Network Segmentation using OPNsense

## 1. Project Overview

This project focuses on building a secure Linux infrastructure using KVM virtualization, consisting of a Web Server, a Database Server, and an OPNsense Firewall. The infrastructure implements network segmentation, traffic filtering, and layered security to minimize unauthorized access.

### Project Objectives

- Deploy Web and Database Servers on Linux.
- Implement network segmentation using OPNsense.
- Enforce firewall policies based on the principle of least privilege.
- Apply defense in depth using OPNsense and UFW.
- Analyze network traffic using Wireshark and tcpdump.
- Develop practical skills in system administration, network security, and troubleshooting.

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

### 4.1 PostgreSQL Connection Refused

**Error**

- The web server received `Connection refused` when connecting to PostgreSQL on TCP port `5432`.
- `hotel.service` failed to start.

![Application log and psql both show Connection refused on PostgreSQL port 5432](docs/images/postgresql-connection-refused.png)

[Incident screenshot from Linux Admin, item 2](https://app.notion.com/p/Linux-Admin-41aa00c39f0e8039b42bf99ffc8b2467#41ea00c39f0e8047a991fafcb71cab22). The screenshot shows the address used during the incident. The current DB address in this lab is `172.16.20.200`.

**Troubleshooting**

Check the PostgreSQL listener on the DB server.

```bash
sudo ss -ltnp 'sport = :5432'
```

**Root cause**

PostgreSQL was listening only on `127.0.0.1:5432`, so the web server could not connect remotely.

**Resolution**

Update `postgresql.conf` to listen on loopback and the DB server's lab interface, as shown in the [repository configuration](configs/db-server/postgressql.conf).

```ini
listen_addresses = 'localhost, 172.16.20.200'
```

Restart PostgreSQL on the DB server.

```bash
sudo systemctl restart postgresql
```

**Verification**

On the DB server, check that `172.16.20.200:5432` is listening.

```bash
sudo ss -ltnp 'sport = :5432'
```

From the web server, confirm TCP connectivity to the DB server.

```bash
nc -vz 172.16.20.200 5432
```

### 4.2 PostgreSQL Client Authentication Failure

**Error**

```text
FATAL: no pg_hba.conf entry for host ...
```

**Troubleshooting**

Check the PostgreSQL logs, identify the web server's source IP from the error, and inspect the rules in `pg_hba.conf`.

```bash
sudo journalctl -u postgresql
```

**Root cause**

No PostgreSQL client authentication rule matched the web server's IP address, database, and role.

**Resolution**

Add the [rule for the web server](configs/db-server/pg_hba.conf) to `pg_hba.conf`.

```conf
host    hotel    hotel    172.16.10.100/32    scram-sha-256
```

Reload PostgreSQL on the DB server.

```bash
sudo systemctl reload postgresql
```

**Verification**

From the web server, confirm that the application role can connect and run a query.

```bash
psql -h 172.16.20.200 -U hotel -d hotel -c 'SELECT 1;'
```

### 4.3 TCP Connection Timeout – Host to Web Server

**Error**

- HTTP requests from the local host to the web server timed out.
- The TCP three-way handshake failed to complete.

**Troubleshooting**

1. On the local host, check that the route to the web server uses the OPNsense WAN IP as its next hop.

   ```bash
   ip route get 172.16.10.100
   ```

2. On OPNsense, capture HTTP traffic on the WAN interface.

   ```bash
   tcpdump -ni vtnet0 'host 172.16.10.100 and tcp port 80'
   ```

   The capture showed repeated TCP SYN packets (`Flags [S]`) without a SYN-ACK response.

   ![WAN packet capture showing repeated SYN packets to the web server on TCP port 80](docs/images/http-timeout-syn.png)

3. In OPNsense, open **Firewall → Log Files → Live View**. Check for `Block private networks from WAN` and `Default deny / state violation rule` entries.

   ![OPNsense WAN log showing HTTP traffic blocked by the default deny rule](docs/images/http-firewall-deny.png)

**Root cause**

- The local host did not have the correct route to the web subnet.
- The WAN interface blocked traffic from private networks, including the lab host.
- The inbound WAN rules did not allow HTTP from the local host to the web server.

**Resolution**

On the local host, add the route using the OPNsense WAN address as the next hop.

```bash
sudo ip route add 172.16.10.0/24 via <OPNSENSE_WAN_IP>
```

Clear **Block private networks** on the OPNsense WAN interface because this lab's WAN uses a private virtual network. Add and apply an inbound firewall rule for HTTP.

| Parameter | Value |
| --- | --- |
| Interface | WAN |
| Direction | In |
| Action | Pass |
| Protocol | TCP |
| Source | Local host IP (`192.168.122.1`) |
| Destination | Web server (`172.16.10.100`) |
| Destination port | `80` |

**Verification**

On the local host, verify the route, test the TCP connection, and check for an HTTP response.

```bash
ip route get 172.16.10.100
nc -vz 172.16.10.100 80
curl -v http://172.16.10.100
```

In OPNsense Live View, look for a `pass` entry for TCP port `80` on WAN. Repeat the WAN capture and confirm that the SYN, SYN-ACK, and ACK packets are all present.

![OPNsense firewall log showing allowed web-to-database traffic on TCP port 5432](docs/images/http-firewall-pass.png)

The `pass` screenshot shows a separate web-to-PostgreSQL flow on TCP port `5432`. It illustrates how allowed traffic appears in Live View. [Source screenshots in Linux Admin](https://app.notion.com/p/Linux-Admin-41aa00c39f0e8039b42bf99ffc8b2467).
