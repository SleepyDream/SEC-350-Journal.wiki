* For Rocky/CentOS, comment out `module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat")` in /etc/rsyslog.conf to get time zone information in logs
* For xubuntu, comment out `$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat`
* Leave VyOS alone for now, it already has a decent log format by default
* To enable authentication logging on VyOS, enter `set system syslog remote <log_server_IP> facility authpriv level info` in the config mode.
* To change a password in VyOS, use `set system login user <name> authentication plaintext-password <password>`
* THIS WILL HAVE YOUR PASSWORD IN PLAINTEXT ON THE TERMINAL, USE `clear` TO WIPE THE SCREEN
* For creating a ssh key pair, use `ssh-keygen` and use the default options. From there, use `ssh-copy-id -i /home/<user>/.ssh/<key_name> <ssh_user>@<ssh_IP>` to send the key to the machine you want to use key authentication with
* To allow authpriv messages to be sent to the log server, add `authpriv.* @<log_server_IP>` to the config file on the client
* The new [syslog config](https://github.com/SleepyDream/SEC-350-Journal/blob/main/03-sec350.conf) dynamically creates new directories based on the host of the logs and then creates new log files for each day and program.
* Chrome Remote Desktop is unreliable and should not be trusted