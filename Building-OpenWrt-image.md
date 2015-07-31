## Building OpenWrt image

This document was written using Ubuntu 14.04.2, but the process shouldn't be so different on other linux distributions.

### Requirements

You need to have the _wiwo_ package, for more info on how to build it read the following [document](https://github.com/CoreSecurity/wiwo/wiki/Building-the-worker).

### Building

Download and extract OpenWrt ImageBuilder, in this case we are going to build an image of OpenWrt Barrier Breaker for architecture ar71xx. For other versions of OpenWrt or architectures visit http://downloads.openwrt.org/.

```
$ wget http://downloads.openwrt.org/barrier_breaker/14.07/ar71xx/generic/OpenWrt-ImageBuilder-ar71xx_generic-for-linux-x86_64.tar.bz2
$ tar jxf OpenWrt-ImageBuilder-ar71xx_generic-for-linux-x86_64.tar.bz2
```

Copy the worker package to the Image Builder package directory.

```
$ cd OpenWrt-ImageBuilder-ar71xx_generic-for-linux-x86_64/
$ cp ../OpenWrt-SDK-ar71xx-for-linux-x86_64-gcc-4.8-linaro_uClibc-0.9.33.2/bin/ar71xx/packages/base/worker_0.1_ar71xx.ipk packages/base/
```

The OpenWrt worker image customize some configuration files to have a plugn'play worker and a device that only is going to be used as a _wiwo worker_, if the device is going to be use in other ways customization to this files are needed.

The following files are going to be customize.

 * /etc/rc.local (execution of the worker binary on startup)
 * /etc/config/wireless (setting wireless interfaces to monitor mode by default)
 * /etc/config/network (setting ethernet interfaces without IP address)

In this document we are going to create this configuration files for [TP-Link MR3020](http://www.tp-link.com/en/products/details/cat-4691_TL-MR3020.html) and [TP-Link MR3040](http://www.tp-link.com/en/products/details/cat-4691_TL-MR3040.html). This files change between devices, if you are building for other please verify the necessary content.

```
$ mkdir -p files/etc/config
$ cat > files/etc/rc.local
# Put your custom commands here that should be executed once
# the system init finished. By default this file does nothing.

# Flush all ip addresses from eth0 interface.
ip addr flush dev eth0

sleep 5

/bin/worker eth0 &

exit 0

[CTRL+D]
$ cat > files/etc/config/network
config interface 'loopback'
        option ifname 'lo'
        option proto 'static'
        option ipaddr '127.0.0.1'
        option netmask '255.0.0.0'

config globals 'globals'
        option ula_prefix 'fdbc:37cb:b05c::/48'

config interface 'lan'
        option ifname 'eth0'
        option force_link '1'
        option type 'bridge'
        option proto 'static'
        option ipaddr '0.0.0.0'
        option netmask '255.255.255.0'

[CTRL+D]
$ cat > files/etc/config/wireless
config wifi-device  radio0
        option type     mac80211
        option channel  11
        option hwmode   11g
        option path     'platform/ar933x_wmac'
        option htmode   HT20

config wifi-iface
        option device   radio0
        option network  lan
        option mode     monitor

[CTRL+D]
```

Replace the DEFAULT_PACKAGES.router value on include/target.mk as show below, this line removes unnecessary packages and includes the worker package.

```
DEFAULT_PACKAGES.router:=dnsmasq iptables ip6tables ppp ppp-mod-pppoe kmod-ipt-nathelper firewall odhcpd odhcp6c
```
```
DEFAULT_PACKAGES.router:=worker
```

To get a list of the supported profiles for this image builder, we execute the following.

```
$ make info
...
TLMR3020:
	TP-LINK TL-MR3020
	Packages: kmod-usb-core kmod-usb2 kmod-ledtrig-usbdev
TLMR3040:
	TP-LINK TL-MR3040
	Packages: kmod-usb-core kmod-usb2 kmod-ledtrig-usbdev
...
```

Build the OpenWrt worker image for TP-LINK TL-MR3020.

```
$ make image FILES=files/ PROFILE=TLMR3020
```

Flash the OpenWrt image to the device, if we have a device that has the TP-LINK firmware we use the openwrt-ar71xx-generic-tl-mr3020-v1-squashfs-factory.bin image, if we already have installed an OpenWrt image we use
sysupgade command.

```
$ ls bin/ar71xx/openwrt-ar71xx-generic-tl-mr3020-v1-squashfs-*
bin/ar71xx/openwrt-ar71xx-generic-tl-mr3020-v1-squashfs-factory.bin
bin/ar71xx/openwrt-ar71xx-generic-tl-mr3020-v1-squashfs-sysupgrade.bin
$ scp bin/ar71xx/openwrt-ar71xx-generic-tl-mr3020-v1-squashfs-sysupgrade.bin root@192.168.1.1:/tmp/
...
$ ssh root@192.168.1.1
openwrt$ sysupgrade -n -v /tmp/openwrt-ar71xx-generic-tl-mr3020-v1-squashfs-sysupgrade.bin
```

Finally we have a _wiwo worker_, we can now test it using the _wiwo manager_.