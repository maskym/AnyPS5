# libkernel

## add Functional

- [sendmsg](../../../core/libs/prx/libkernel/Socket/src/Udp.cpp) (libkernel) with control data on a Windows Unix socket that cannot pass descriptors (anything but a stream or seqpacket socketpair end, for example a datagram pair) fails with `EINVAL` when the control length is outside 12 to 2048 bytes and with `EFAULT` when the control buffer is unreadable, as FreeBSD 11.4's `sendit` and `sockargs` do, then throws. Control data on an IP socket throws before either check, on every host.
