### Increase /tmp size
Rack usess `/tmp` to store content of uploaded file. Newer distros use tmpfs for `/tmp` and it's limited to half of physical memory. To increase its size edit `/etc/fstab`:
```
none /tmp tmpfs size=8G 0 0
```