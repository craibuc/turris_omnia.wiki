## Instructions

### Make a directory to contain Torguard.net's configurations
~~~bash
$ cd /etc/openvpn
$ mkdir net.torguard
$ cd net.torguard
~~~

### Create a file to contain credentials
~~~bash
$ cat >> credential.auth
account 
password
~~~
<kbd>CTRL</kbd>+<kbd>d</kbd> to save and exit

### Copy certificate and key files from local machine to Turris

~~~bash
user@local:~$ scp ca.crt root@192.168.1.1:/etc/openvpn/net.torguard/ca.crt
user@local:~$ scp ta.key root@192.168.1.1:/etc/openvpn/net.torguard/ta.key
~~~

### Create openvpn configuration

~~~bash
$ cd /etc/config
$ mv openvpn openvpn.bak
$ cat >> openvpn
config openvpn 'torguard_vpn'
	option dev 'tun'
	option nobind '1'
	option verb '3'
	option comp_lzo 'yes'
	option fast_io '1'
	option client '1'
	list remote 'ca.torguardvpnaccess.com 1912'
	option proto 'udp'
	option resolv_retry 'infinite'
	option auth 'SHA256'
	option cipher 'AES-128-CBC'
	option ca '/etc/openvpn/net.torguard/ca.crt'
	option tls_auth '/etc/openvpn/net.torguard/ta.key 1'
	option auth_user_pass '/etc/openvpn/net.torguard/credential.auth'
	option persist_tun '1'
	option persist_key '1'
	option remote_cert_tls 'server'
	option reneg_sec '0'
~~~
<kbd>CTRL</kbd>+<kbd>d</kbd> to save and exit