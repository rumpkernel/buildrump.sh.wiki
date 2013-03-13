This page documents the host commands necessary to access the host's networking from a rump kernel.  You should use them only as rough guides and replace the interface numbers with ones relevant for your setup.  The examples here will allow your rump kernel's `virt0` to send and receive packets via the host's `eth0`.

## Linux

This was tested on [Void Linux](http://voidlinux.eu).  Details may vary on your distribution.

* `brctl addbr br0`
* `brctl addif br0 eth0`
* `brctl addif br0 tun0` # do this only when the rump kernel is running

Maybe someone knows how to create a permanent `tun` interface instance on Linux, so that the last step doesn't have to wait until the rump kernel is running?

## DragonFly BSD

DragonFly is almost the same as NetBSD.  The difference is that there is no brconfig(8) and ifconfig(8) is used for that purpose.

* `ifconfig tap0 create`
* `ifconfig tap0 up`
* `ifconfig bridge0 create`
* `ifconfig bridge0 addm eth0 addm tap0`
* `ifconfig bridge0 up`