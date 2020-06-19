# Installation
Steps to install the [Gerbera](http://docs.gerbera.io/en/latest/index.html), UPnP media server.

## Luci
Go to System > Software
* click <kbd>Update lists...</kbd> to ensure that the package manager has a current list of packages
* type `gerbera` in the `Download and install package`, then click <kbd>OK</kbd>
* if you have the router's update approval set to `Update approval needed`, you'll need to go to Foris an approve the package's installation
* In Luci, go to System > Startup, scroll until you find `gerbera`, click <kbd>Disabled</kbd>, then <kbd>Restart</kbd>

## Terminal
* `ssh` to the router
* type `service gerbera start` to create the configuration file
* edit `/etc/config/gerbera`; ensure that it resembles:
~~~bash
cat /etc/config/gerbera
config gerbera config
	option enabled	'1'
	option debug	'0'
	option user	'gerbera'
	option group	'gerbera'
	option home	'/tmp/gerbera'

~~~
* type `service gerbera start` to start the service
* get the URL from `/tmp/gerbera/gerbera.html`

# Gerbera
Open the URL in a browser
Using the <kbd>File System</kbd> button, navigate to the folder that contains the desired content (e.g. `/srv/minidlna/video`, `/mnt/raid/Media/Videos`), then click <kbd>Add Item</kbd> to add the folder; repeat with other folders if necessary

# DLNA client
The Gerbera service should be visible in the DLNA client and contain content
