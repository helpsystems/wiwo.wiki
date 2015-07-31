## Building the worker

This document was written using Ubuntu 14.04.2, but the process shouldn't be so different on other linux distributions.

### Requirements

Install necessary requirements.

`$ sudo apt-get install build-essential git subversion libpcap-dev gawk zlib1g-dev libncurses5-dev ccache`

### Building

Download wiwo source code.

```
$ git clone https://github.com/CoreSecurity/wiwo.git
```

Download and extract OpenWrt SDK, in this case we are going to build the worker for OpenWrt Barrier Breaker (ar71xx). For other versions of OpenWrt or architectures visit http://downloads.openwrt.org/.

```
$ wget http://downloads.openwrt.org/barrier_breaker/14.07/ar71xx/generic/OpenWrt-SDK-ar71xx-for-linux-x86_64-gcc-4.8-linaro_uClibc-0.9.33.2.tar.bz2
$ tar xjf OpenWrt-SDK-ar71xx-for-linux-x86_64-gcc-4.8-linaro_uClibc-0.9.33.2.tar.bz2
```

Copy the worker code to the package directory and build it.

```
$ cd OpenWrt-SDK-ar71xx-for-linux-x86_64-gcc-4.8-linaro_uClibc-0.9.33.2/
$ cp -r ../wiwo/worker/ package/
$ make
```

Install worker package.

```
$ ls bin/ar71xx/packages/base/
Packages  Packages.gz  worker_0.1_ar71xx.ipk
$ scp bin/ar71xx/packages/base/worker_0.1_ar71xx.ipk root@192.168.1.1:/tmp/
...
$ ssh root@192.168.1.1
openwrt$ opkg install /tmp/worker_0.1_ar71xx.ipk
```