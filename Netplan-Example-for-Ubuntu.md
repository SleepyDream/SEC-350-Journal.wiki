network:
    version: 2
    renderer: networkd
    ethernets:
        ens18:
            addresses:
                - 172.16.50.4/29
            nameservers:
                addresses: [172.16.50.2]
            routes:
                - to: default
                  via: 172.16.50.2