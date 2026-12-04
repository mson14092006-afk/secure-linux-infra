# OPNsense Interface Assignment

## Interface Configuration

| Interface | Virtual NIC | Linux Bridge | IPv4 Address | Network Type |
|-----------|-------------|--------------|--------------|--------------|
| WAN | vtnet0 | virbr0 | DHCP | NAT |
| OPT1 | vtnet1 | virbr6 | 172.16.10.1/24 | Isolated |
| OPT2 | vtnet2 | virbr7 | 172.16.20.1/24 | Isolated |

## Interface Roles

- **WAN:** Provides connectivity to the host network through libvirt NAT.
- **OPT1:** Serves as the default gateway for the Web Network (172.16.10.0/24).
- **OPT2:** Serves as the default gateway for the Database Network (172.16.20.0/24).