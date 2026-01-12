* eth0 is WAN, eth1 is DMZ, and eth2 is LAN
* WAN IP is 10.0.17.122/24
* DMZ IP is 172.16.50.2/29
* LAN IP is 172.16.150.2/24
* Gateway and DNS IP is 10.0.17.2 for WAN, and the firewall interface IP for devices on each subnet
* Make sure to be in `configure` when entering commands. Check this by looking for the # before the terminal entry
* `vyos@fw1-reece#`
* `set system host-name **hostname**` to set hostname
* `set interface ethernet ethX address IP/netmask` to set the IP of each interface
* For setting the NAT rule from DMZ to WAN:
* `set nat source rule 10 description "NAT FROM DMZ to WAN"`
* `set nat source rule 10 outbound-interface name eth0` THEY CHANGED THE SYNTAX FOR THIS!!!!
* `set nat source rule 10 source address 172.16.50.0/29`
* `set nat source rule 10 translation address masquerade`
* For the route allowing traffic out from the firewall:
* `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
* For allowing DNS forwarding from the DMZ:
* `set system name-server 10.0.17.2`
* Make sure to `commit` and `save` after putting in commands