* CHANGE FROM OLDER VERSIONS OF VYOS: `set firewall` now requires specifying IPv4 or IPv6 when setting firewall rules.
* Example: `set firewall ipv4 name {firewall_name} rule 1 action accept`
* MAKE SURE TO DOUBLE CHECK THE IPs ON THE NETWORK DIAGRAM, IT LISTED MGMT01 AS 172.16.150.5 WHEN IT WAS 172.16.150.10 AND CAUSED PROBLEMS WITH FIREWALL RULES AND PINGING INTO THE VOID
* For RIP routing, specify the interface to listen to and the network to advertise on both routers
* To create firewalls and zones for each network, first create the zones and then assign the respective interface for each of the networks
* `set firewall zone WAN`
* `set firewall zone DMZ`
* `set firewall zone LAN`
* `set firewall zone WAN member interface eth0`
* `set firewall zone DMZ member interface eth1`
* `set firewall zone LAN member interface eth2`
* From there, run `set firewall ipv4 name {firewall_name} default-action drop` and `set firewall ipv4 name {firewall_name} default-log`, with the names being {zone}-to-{zone}, making sure that there is one for each direction, such as LAN-to-WAN and WAN-to-LAN.
* Follow this up with `set firewall zone {zone} from {zone2} firewall name {zone2}-to-{zone}` for both firewalls (Remember to `commit` and `save`)
* Rules for each firewall are simple, start each rule with `set firewall ipv4 name {firewall_name} rule {rule_number}`
* For allowing traffic through, use `action accept`
* For setting a description, use `description "{description}"`
* For specifying a destination address, use `destination address {IP_address}`. Make sure to add a netmask if specifying a whole network instead of one device
* For specifying a destination address, use `destination port {port_number}`
* For specifying a source address or port, do the same as the destination options but replace `destination` with `source`
* For specifying a protocol, use `protocol {protocol}`
* Make sure to remember to add `action accept` to rules
* If you need to debug a rule, run `tail -f /var/log/messages.1` and add on grep to filter for the firewall you are looking for
* To export firewall commands, use `show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"` (Yes this sucks to enter)
* Firewall configs have been exported to github
