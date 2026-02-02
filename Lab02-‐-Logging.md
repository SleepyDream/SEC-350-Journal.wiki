* For Rocky/CentOS, comment out `module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat")` in /etc/rsyslog.conf to get time zone information in logs
* For xubuntu, comment out `$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat`
* Leave VyOS alone for now, it already has a decent log format by default
* To enable authentication logging on VyOS, enter `set system syslog remote 172.16.50.5 facility authpriv level info` in the config mode.
* To change a password in VyOS, use `set system login user <name> authentication plaintext-password <password>`
* THIS WILL HAVE YOUR PASSWORD IN PLAINTEXT ON THE TERMINAL, USE `clear` TO WIPE THE SCREEN
* 