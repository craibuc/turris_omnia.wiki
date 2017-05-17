## Client configuration

### Create public/private 
    $ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

### Copy the contents of the id_rsa.pub file to your clipboard
    $ pbcopy < ~/.ssh/id_rsa.pub

### Create config file (if using dedicated public/private keys)
~~~bash
$ cd ~/.ssh
$ cat >> config
Host turris.lan
  IdentityFile ~/.ssh/lan.turris
~~~
* press <kbd>ctrl</kbd>+<kbd>d</kbd>

## Server configuration

### Connect to Turris
    $ ssh root@192.168.1.1

### Create authorize_keys file
    # mkdir ~/.ssh
    # chmod 0700 ~/.ssh
    # cat > ~/.ssh/authorized_keys

* paste the contents of `id_rsa.pub`
* press <kbd>ctrl</kbd>+<kbd>d</kbd>

### Set file permissions
    # chmod 0600 ~/.ssh/authorized_keys
