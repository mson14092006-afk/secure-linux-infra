# Database Server Firewall Policy

## Default Policy

- Incoming: Deny
- Outgoing: Allow

## Allowed Traffic

| Source | Destination Port | Protocol | Action |
|---|---|---|---|
| 172.16.10.100/32 | 5432 | TCP | Allow |

## Configuration Commands

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 172.16.10.100 to any port 5432 proto tcp
sudo ufw enable
```

## Verification

```bash
sudo ufw status verbose
```