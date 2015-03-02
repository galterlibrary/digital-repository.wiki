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

### File Characterization
#### ffmpeg
https://trac.ffmpeg.org/wiki/CompilationGuide/Centos
For AAC support needs to be compiled from source

### ImageMagic
To get jp2 support see below and follow http://www.imagemagick.org/script/install-source.php#unix
```
sudo yum install openjpeg2-devel
./configure --prefix=/usr --with-modules --with-perl=/usr/bin/perl --with-jp2 --enable-shared --disable-static --without-magick-plus-pus
```