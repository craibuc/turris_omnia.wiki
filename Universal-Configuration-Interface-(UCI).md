# UCI

[UCI (Unified Configuration Interface) – Technical Reference](https://openwrt.org/docs/techref/uci)

## Usage

### Show

List settings for `/etc/config/minidlna`:

```bash
# uci show minidlna
minidlna.config=minidlna
minidlna.config.port='8200'
minidlna.config.interface='br-lan'
minidlna.config.friendly_name='MiniDLNA (Turris)'
minidlna.config.db_dir='/var/run/minidlna'
minidlna.config.log_dir='/var/log'
minidlna.config.log_level='debug,http=off,tivo=off,artwork=off'
minidlna.config.inotify='1'
minidlna.config.notify_interval='900'
minidlna.config.serial='12345678'
minidlna.config.model_number='1'
minidlna.config.root_container='.'
minidlna.config.album_art_names='Cover.jpg/cover.jpg/AlbumArtSmall.jpg/albumartsmall.jpg/AlbumArt.jpg/albumart.jpg/Album.jpg/album.jpg/Folder.jpg/folder.jpg/Thumb.jpg/thumb.jpg'
minidlna.config.media_dir='V,/mnt/raid/Media/Movies' 'V,/mnt/raid/Media/Series'
minidlna.config.enabled='1'
```
### Set

Set a settings value:

```bash
uci set minidlna.config.enabled=0
```

### Commit/reload 

Save changes and reload Luci:


```bash
uci commit wireless
luci-reload
```