Intro
-----

I'll show you how to interact with a peripheral BLE device use BlueZ, a [USB dongle](http://www.amazon.com/gp/product/B009ZIILLI/ref=oh_aui_detailpage_o09_s00?ie=UTF8&psc=1), and [TI's Sensor Tag](http://www.ti.com/tool/cc2541dk-sensor#buy). You can read TI's [SensorTag User's Guide](http://processors.wiki.ti.com/index.php/SensorTag_User_Guide) for an in depth description of how the hardware works. The device has a variety of sensors. In this example I will be accessing the accelerometer data.

Hcitool
------
After [installing](http://www.bluez.org/download/) bluez, you should have a program called hcitool. hcitool is capable of detecting and connecting to peripheral devices. Hit ths die button of the SensorTag to make it visible. Then use hcitool to find it
```
peter:~/Documents$ sudo hcitool lescan
BC:6A:29:AE:D8:12 SensorTag
```
You can also check to see addtional information a device might be advertising
```
peter:~/Documents$ sudo hcitool leinfo BC:6A:29:AE:D8:12
Requesting information ...
	Handle: 64 (0x0040)
	LMP Version: 4.0 (0x6) LMP Subversion: 0x140
	Manufacturer: Texas Instruments Inc. (13)
	Features: 0x01 0x00 0x00 0x00 0x00 0x00 0x00 0x00
```