* For edge01 (RIP fw01), set up NTP on the DMZ network (The one line needed is in the config file)
* To make web01 (Or whatever replaces it) receive NTP, install chrony and edit the config in `/etc/chrony.conf`
* Add the line `server 172.16.50.2 iburst` to it and restart chrony. Check the systemctl status to double check that it worked

***

* For running a DHCP server on Ubuntu, install Kea with `sudo apt install isc-kea-dhcp4-server -y`
* `/etc/kea` has an example config file, but I have made an [example one](https://github.com/SleepyDream/SEC-350-Journal/blob/main/kea-dhcp4-sec-350.conf) that should be perfect for this assessment
* Run `sudo chown _kea:root [config_file_name]` and `sudo systemctl restart isc-kea-dhcp4-server` to make sure Kea is using the new config
* Look in `/var/lib/kea/kea-leases4.csv` or check wks01 to see if it has an IP

***

* NGINX can work as a reverse proxy, web server, load balancer, and web cache, but we just want the web server
* `sudo apt install nginx` to install it, and then `sudo systemctl start nginx` to start it, along with `sudo systemctl enable nginx` to start it on boot
* Web content is still served from `/var/www/html`, so throw a [dummy html file](https://github.com/SleepyDream/SEC-350-Journal/blob/main/index.html) in there
* Also make sure to replace nginx.conf in `/etc/nginx` with [this new config](https://github.com/SleepyDream/SEC-350-Journal/blob/main/nginx.conf).
* Restart nginx and then the website should be live
* MAKE SURE TO DO THIS BEFORE LOCKING DOWN THE FIREWALL, OTHERWISE IT WILL SUCK

***

* `ssh-keygen` works fine on windows, but there is no `ssh-copy-id`
* Instead, there is this powershell one-liner: `type $env:USERPROFILE\.ssh\id_rsa.pub | ssh [user]@[ip] "cat >> .ssh/authorized_keys"`