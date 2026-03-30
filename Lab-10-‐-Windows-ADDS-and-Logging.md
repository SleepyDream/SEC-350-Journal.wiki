* ADDS requires a ton of ports to be opened
* For TCP:
    * Source:
        * 49152-65535 (RPC negotiates ports with the client, which it can do over a ton of different ports and without requiring knowledge of the underlying network)
        * 53 (DNS, I hope you know what this is)
    * Destination:
        * 53 (DNS)
        * 88 (Kerberos, network authentication)
        * 123 (NTP, its about time)
        * 135 (RPC Endpoint Mapper, allows RPC to work)
        * 389 (LDAP, or Lightweight Directory Access Protocol, used for AD services)
        * 445 (SMB, usually used for network shares)
        * 464 (Kerberos password changing)
        * 636 (LDAP SSL, just LDAP but *secure*)
        * 3268-3269 (LDAP GC, or LDAP Global Catalog, allows queries across an entire AD forest instead of just a single domain. 3269 is the same but for SSL)
        * 9389 (ADWS, or Active Directory Web Services, allows a web-service interface to AD services)
        * 49152-65535 (Distributed File System Replication over RPC, allows data replication between servers)
* For UDP:
    * Source:
        * 49152-65535 (RPC)
        * 53 (DNS)
    * Destination:
        * 53 (DNS)
        * 88 (Kerberos)
        * 123 (NTP)
        * 389 (LDAP)
        * 464 (Kerberos password changing)
* Made three port groups to simplify configuration: AD-TCP (With all the TCP ports), AD-UDP (With all the UDP ports), and AD-RPC (With the RPC and DNS ports, just for source ports since UDP and TCP source ports are the same)
* DHCP server has been changed to set DNS to mgmt02
* To allow for Wazuh agent installation, a temporary hole was opened in the management firewall (Not optimal, but it was the simplest option I could get working)
* When sending commands or other config to other machines and SSH isn't available, use [password pusher](https://eu.pwpush.com/)
