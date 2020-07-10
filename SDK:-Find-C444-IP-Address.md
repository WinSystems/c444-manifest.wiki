# How to find your IP Address

1. Directly from Target

   `ip a`

   `sudo cat /var/lib/connman/ethernet_<macaddr>_cable/settings`

2. By Scanning Netowrk

   `sudo nmap -sP 172.31.201.0/24 | awk '/Nmap scan report for/{printf ;}/MAC Address:/{print " => ";}' | grep 00:01:45 | sort`