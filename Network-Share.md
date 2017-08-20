# Introduction
Instructions to create a network shared on the Turris Omnia router.

# Instructions
## Luci

Go to http://192.168.1.1/cgi-bin/luci/
From the Services menu, select Network Shares:

## ssh

Edit `/etc/config/samba`

~~~bash
root@turris:~# cat /etc/config/samba

config samba
	option workgroup 'WORKGROUP'
	option homes '0'
	option name 'Omnia'
	option description 'Turris Omnia router'

config sambashare
	option name 'raid'
	option path '/mnt/raid'
	option read_only 'no'
	option create_mask '0644'
	option dir_mask '0755'
	option guest_ok 'yes'
~~~

