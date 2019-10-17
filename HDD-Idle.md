Luci > Services > HDD Idle

Modify settings file `/etc/config/hd-idle`:
~~~
config hd-idle
  option idle_time_unit 'minutes'
  option idle_time_interval '10'
  option enabled '1'
~~~

Idle all HDD after 10 minutes.