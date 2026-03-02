* For edge01 (RIP fw01), set up NTP on the DMZ network (The one line needed is in the config file)
* To make web01 (Or whatever replaces it) receive NTP, install chrony and edit the config in `/etc/chrony.conf`
* Add the line `server 172.16.50.2 iburst` to it and restart chrony. Check the systemctl status to double check that it worked

***

* For running a DHCP server on Ubuntu, install Kea with `sudo apt install isc-kea-dhcp4-server -y`
* `/etc/kea` has an example config file, but I have made an example one that should be perfect for this assessment
