* For Rocky/CentOS, comment out `module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat")` in /etc/rsyslog.conf to get time zone information in logs
* For xubuntu, comment out `$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat`
* Leave VyOS alone for now, it already has a decent log format by default