* log01-reece IP is 172.16.50.5/29 (May change with future labs when moved to MGMT subnet)
* Rocky/Cent-OS uses DNF for package managing, but Yum also works out of habit
* Check if rsyslog is installed and install it with `sudo yum install rsyslog` if needed
* Also check if nano is installed. Sure, vim is there, but nano is less annoying for changing config files
* Allow port 514 over UDP and TCP on log01 (The --permanent part is to save it over reboots):
* `sudo firewall-cmd --add-port=514/udp --permanent`
* `sudo firewall-cmd --add-port=514/tcp --permanent`
* `sudo firewall-cmd --reload`
* Check /etc/rsyslog.conf for the sections titled #Provide UDP syslog reception and #Provide TCP syslog reception
* Uncomment the module and input lines in each section
* On web01 and other computers that logging is desired on, make sure rsyslog is installed and create a config file /etc/rsyslog.d/sec350.conf
* Put the line `user.notice @LOG_SERVER_IP` in there and restart rsyslog
* Use `logger -t test TESTMESSAGE` to send a test message to the log server (Does not require sudo)
* Use `sudo tail -f /var/log/messages` on log01 to check for the message