* THERE IS A NAT RULE REDIRECTING ALL SSH TRAFFIC THROUGH FW01 TO JUMP, REMEMBER THAT TRYING TO SSH TO WEB01 FROM MGMT01 WILL CONNECT YOU TO JUMP
* To handle the big issue of getting the SSH key to Jump from rw01, first start by creating a *name*-jump user with a temporary password
* From there, configure fw01 to allow SSH from WAN to Jump (NAT rule and WAN-to-DMZ rule)
* For the WAN-to-DMZ rule, set the destination address to 172.16.50.4 and port to 22. Set the protocol to tcp and the action to accept
* For the NAT rule, set the translation address to 172.16.50.4 and the port to 22. Set the destination port to 22 and protocol to tcp (`set nat destination rule [rule_number]`)
* ssh-copy-id is your friend from here, use `ssh-copy-id -i [path-to-key] [jump_user]@10.0.17.122` to send the key over
* Make sure `/home/[rw_user]/.ssh` actually exists, otherwise it will error
* Afterwards, run `sudo passwd -d [jump_user]` to remove the password
* Now when using ssh from rw01 to jump, use `ssh -i ~/keys/[key_name] [jump_user]@10.0.17.122` to log in (Trying to do it without the key will not work)
* Added [Jump's Netplan config](https://github.com/SleepyDream/SEC-350-Journal/blob/main/Jump_Netplan.yaml) to the repository
* To send the Wazuh agent config to Jump, split the provided command from Wazuh into the curl for the .deb file and the actual installation command. Run the curl section on MGMT01. Use `sudo scp [path_to_file] [jump_admin_user]@172.16.50.4:[path_to_directory_where_file_will_go]` to send the .deb file over. SSH into Jump and run the second half of the command while in the directory you put the .deb file

* Honestly, this lab wasn't super hard. Knowing about ssh-copy-id before this was a massive help, as it makes ssh key pairs so much easier. Figuring out having a password-less user wasn't too hard. Having a tiny bit of bash knowledge helped figuring out the Wazuh agent setup.