* To handle the big issue of getting the SSH key to Jump from rw01, first start by creating a *name*-jump user with a temporary password
* From there, configure fw01 to allow SSH from WAN to Jump (NAT rule and WAN-to-DMZ rule)
* ssh-copy-id is your friend from here, use `ssh-copy-id -i [path-to-key] [jump_user]@172.16.50.4` to send the key over
* Afterwards, run `passwd -d [jump_user]` to remove the password