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

### 3.1 Prepare the lab

Create three VMs on a Linux host running KVM/libvirt. This guide uses Ubuntu Server 24.04 LTS for both Linux guests, with Python 3.12 on the web VM, and OPNsense for the firewall VM.

| VM | Operating system | Network attachment and IPv4 address |
| --- | --- | --- |
| OPNsense | OPNsense | WAN on `default` (NAT, DHCP), OPT1 on `web-net` (isolated, `172.16.10.1/24`), OPT2 on `db-net` (isolated, `172.16.20.1/24`) |
| Web server | Ubuntu Server 24.04 LTS | `web-net` (isolated, `172.16.10.100/24`), gateway `172.16.10.1` |
| DB server | Ubuntu Server 24.04 LTS | `db-net` (isolated, `172.16.20.200/24`), gateway `172.16.20.1` |

Use the [libvirt network definitions](configs/libvirt/) to create and start the isolated networks on the host. Reuse the existing `default` network if it matches `nat.xml`.

```bash
for net in web-net db-net; do
  sudo virsh net-define "configs/libvirt/$net.xml"
  sudo virsh net-start "$net"
done
```

On each Ubuntu VM, run `ip -br link` and check that the interface name matches the template. Copy the matching [web](configs/web-server/netplan.yaml) or [DB](configs/db-server/netplan.yaml) template to the VM. From the VM console, replace the existing Netplan configuration for that interface to avoid conflicting DHCP settings, then test it.

```bash
sudo netplan try
ip -br addr
ip route
```

Use temporary NAT access during setup if a VM needs to download packages or clone GitHub repositories before the lab firewall is ready.

### 3.2 Configure the web server

On the web VM, clone [hotel-app](https://github.com/mson14092006-afk/hotel-app) into your home directory. For an existing checkout at that path, use `git -C ~/hotel-app pull --ff-only`.

```bash
sudo apt update
sudo apt install -y git python3-venv nginx
git clone https://github.com/mson14092006-afk/hotel-app.git ~/hotel-app
cd ~/hotel-app
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
touch .env
chmod 600 .env
nano .env
```

Create `.env` once on a fresh checkout. Use the [environment template](configs/web-server/example.env) for any Brevo settings. For an HTTP-only lab, set the following values and replace the password and secret placeholders. URL-encode the password in `DATABASE_URL` if it contains reserved URL characters.

```dotenv
APP_ENV=development
MAIL_BACKEND=console
SECRET_KEY=replace-with-a-random-secret
DATABASE_URL=postgresql://hotel:REPLACE_ME@172.16.20.200:5432/hotel
```

Save this user service as `~/.config/systemd/user/hotel-app.service`. Create its parent directory with `mkdir -p ~/.config/systemd/user`.

```ini
[Unit]
Description=Hotel application

[Service]
WorkingDirectory=%h/hotel-app
EnvironmentFile=%h/hotel-app/.env
ExecStartPre=%h/hotel-app/.venv/bin/flask --app app:create_app() db upgrade
ExecStart=%h/hotel-app/.venv/bin/gunicorn --bind 127.0.0.1:8000 app:create_app()
Restart=on-failure

[Install]
WantedBy=default.target
```

Once PostgreSQL and the OPNsense DB rule are ready, start the service. The pre-start command applies the database migrations before Gunicorn starts.

```bash
sudo loginctl enable-linger "$USER"
systemctl --user daemon-reload
systemctl --user enable --now hotel-app
```

For NGINX, copy [hotel.conf](configs/web-server/hotel.conf) to the web VM and install it from the directory containing the copied file. It listens on TCP `80` and uses `proxy_pass http://127.0.0.1:8000;` to forward requests to Gunicorn. The supplied [nginx.conf](configs/web-server/nginx.conf) shows the `sites-enabled` include.

```bash
sudo install -m 644 hotel.conf /etc/nginx/sites-available/hotel.conf
sudo ln -sfn /etc/nginx/sites-available/hotel.conf /etc/nginx/sites-enabled/hotel.conf
sudo nginx -t && sudo systemctl reload nginx
```

### 3.3 Configure PostgreSQL and UFW

On the DB VM, install PostgreSQL and create the application role and database. Enter the same password used in the web VM's `.env`.

```bash
sudo apt update
sudo apt install -y postgresql ufw
sudo -u postgres createuser --pwprompt hotel
sudo -u postgres createdb --owner=hotel hotel
sudo -u postgres psql -c 'SHOW config_file;' -c 'SHOW hba_file;'
```

Edit the two paths reported by PostgreSQL.

**`postgresql.conf`** ([listener settings](configs/db-server/postgressql.conf))

```conf
listen_addresses = 'localhost, 172.16.20.200'
port = 5432
```

**`pg_hba.conf`** ([authentication rule](configs/db-server/pg_hba.conf)). Place this entry before any broader matching rule because PostgreSQL uses the first match.

```conf
host    hotel    hotel    172.16.10.100/32    scram-sha-256
```

Apply the [UFW policy](configs/db-server/ufw.md) from the VM console.

```bash
sudo systemctl restart postgresql
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 172.16.10.100 to any port 5432 proto tcp
sudo ufw enable
sudo ufw status verbose
```

### 3.4 Configure OPNsense

Apply the [interface assignments](configs/opnsense/interfaces.md) from the topology above. WAN receives a private IPv4 address via DHCP from libvirt. On this lab WAN, clear **Block private networks** so that the HTTP rule can match the host's private source address.

Add these inbound IPv4 pass rules on their respective interfaces. See the [OPNsense rule screenshots](configs/opnsense/firewall.md).

| Interface | Source | Destination | Protocol |
| --- | --- | --- | --- |
| WAN | `192.168.122.1` | `172.16.10.100:80` | TCP |
| OPT1 | `172.16.10.100/32` | `172.16.20.200/32` | ICMP Echo Request |
| OPT1 | `172.16.10.100/32` | `172.16.20.200:5432` | TCP |

### 3.5 Add the host route and test HTTP

On the Linux host, replace the placeholder with the DHCP address shown on the **OPNsense WAN** interface. The route uses OPNsense as the next hop for the web subnet. This route lasts until the host reboots or networking is reset.

```bash
WAN_IP="OPNSENSE_WAN_IPV4"
sudo ip route replace 172.16.10.0/24 via "$WAN_IP" dev virbr0
ip route get 172.16.10.100
curl -i http://172.16.10.100/
```

The route lookup should show the OPNsense WAN as the next hop and `192.168.122.1` as the source. The `curl` command should return the application's HTTP response through NGINX.

## 4. Troubleshooting Diary
