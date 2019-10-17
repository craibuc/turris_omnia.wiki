## Install package

* From System | Software page, install `luci-app-minidlna` and `minidlna` packages

## Create configuration file

~~~bash
root@turris:~$ cd /etc/config
root@turris:/etc/config$ cat minidlna

config minidlna 'config'
	option port '8200'
	option interface 'br-lan'
	option db_dir '/var/run/minidlna'
	option log_dir '/var/log'
	option log_level 'general,artwork,database,inotify,scanner,metadata,http,ssdp=debug'
	option inotify '1'
	option notify_interval '900'
	option serial '12345678'
	option model_number '1'
	option root_container '.'
	option album_art_names 'Cover.jpg/cover.jpg/AlbumArtSmall.jpg/albumartsmall.jpg/AlbumArt.jpg/albumart.jpg/Album.jpg/album.jpg/Folder.jpg/folder.jpg/Thumb.jpg/thumb.jpg'
	option friendly_name 'Turris DLNA'
	option enabled '1'
	list media_dir 'V,/mnt/jetdrive/Movies'
	list media_dir 'P,/mnt/jetdrive/Pictures'
	list media_dir 'V,/mnt/jetdrive/Series'
	list media_dir 'V,/mnt/jetdrive/Videos'
	list media_dir 'A,/mnt/jetdrive/Music'
~~~
<kbd>ctrl</kbd> + <kbd>d</kbd> to save and exit

## Start service

* From System | Startup page, <kbd>Enable</kbd> and <kbd>Start</kbd> service
