* Need to find a CRD replacement... Linux desktop environments don't play nice with it
* The agent config file is `/var/ossec/etc/ossec.conf` and requires root to access
* Install command for wazuh (Not the agent) is `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i`
* SAVE THE PASSWORD IT SPITS OUT, CHANGING IT SUCKS
* To make a new agent, go to the agents page on the dashboard and select the OS (Rocky is CentOS under the hood), server is 172.16.200.10, and make sure to create a new group called linux. From there, copy the command it gives and run it (SSH is a blessing) on the host you want to monitor.
* Afterwards, use systemctl to enable and start wazuh-agent