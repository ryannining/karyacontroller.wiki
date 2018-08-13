After setting up WIFI and successfully connected to your hotspot, and you already know the IP Address, next thing you need to do is upload the karyacnc web files into wemos D1 flash. To do that first open web browser and go to the wemos IP Address. For example `http://192.168.1.15/upload`

And then one by one upload files from [KaryaCNC github](https://github.com/ryannining/karyacnc)

1. index.html
2. costy-x.js
3. serial.js
4. Potrace.js

After all files succesfully uploaded, then you can open `http://192.168.1.15/` and as you can see its Karyacnc software, for gcode generator and gcode sender. If you have gcode from Cura or other, just paste the gcode into the Gcode editor. And click Execute.

