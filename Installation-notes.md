### Increase /tmp size
Rack usess `/tmp` to store content of uploaded file. Newer distros use tmpfs for `/tmp` and it's limited to half of physical memory. To increase its size edit `/etc/fstab`:
```
none /tmp tmpfs size=8G 0 0
```
### Increase jetty header buffer
Add to `jetty.xml`:
```
<Call name="addConnector">
  <Arg>
    <New class="org.eclipse.jetty.server.nio.SelectChannelConnector">
      ...
      <Set name="requestHeaderSize">16192</Set>
      ...
```


### Adding a field
https://github.com/projecthydra/sufia/issues/904