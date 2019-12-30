**Required Hardware**
* Rasberry-PI 4
* Windows machine
* SD-card/usb-reader

**Steps**

1. Download [balenaEtcher](https://www.balena.io/etcher/) to mount the image onto your drive

2. Download a compatible CentOS 7 image file [here](http://isoredirect.centos.org/altarch/7/isos/armhfp/)

3. Open balenaEtcher and select the .zip file and it will do the entire process for you, simply remove the media when it finishes and insert into Pi.

**Notes**

* If you want to allocate the full drive in your newly installed image issue this command

**[root@host ~]# /usr/bin/rootfs-expand**


For additional help see [this](https://wiki.centos.org/SpecialInterestGroup/AltArch/armhfp) page on the CentOS wiki.