## Cho truy cập HTTP

WAN · Pass IPv4 TCP từ máy host `192.168.122.1` đến web server `172.16.10.100:80`.

![Rule OPNsense cho truy cập HTTP](images/firewall-http.png)

## Cho ping

OPT1 · Pass IPv4 ICMP Echo Request từ web server `172.16.10.100` đến DB server `172.16.20.200`.

![Rule OPNsense cho ping](images/firewall-ping.png)

## Cho truy cập DB

OPT1 · Pass IPv4 TCP từ web server `172.16.10.100` đến PostgreSQL `172.16.20.200:5432`.

![Rule OPNsense cho truy cập DB](images/firewall-db.png)
