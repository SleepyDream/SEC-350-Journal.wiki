* To handle the big issue of getting the SSH key to Jump from rw01, first start by creating a *name*-jump user with a temporary password
* From there, configure fw01 to allow SSH from WAN to Jump (NAT rule and WAN-to-DMZ rule)
* ssh-copy-id is your friend from here, use `ssh-copy-id -i [path-to-key] [jump_user]@10.0.17.122` to send the key over
* Make sure `/home/[rw_user]/.ssh` actually exists, otherwise it will error
* Afterwards, run `sudo passwd -d [jump_user]` to remove the password
* Now when using ssh from rw01 to jump, use `ssh -i ~/keys/[key_name] [jump_user]@10.0.17.122` to log in (Trying to do it without the key will not work)