**Please note that the issue below has now been resolved.** The official archlinuxarm.org kernel has [been patched](http://archlinuxarm.org/forum/viewtopic.php?f=53&t=8750), and it is once again safe to allow your kernel to be upgraded as part of the `pacman -Syu` process.

Accordingly, I have released a version 1.1.5 of the Arch Linux live-USB ([here](https://github.com/sakaki-/archlinux-on-b3)); users of earlier releases, who 'pinned' their 3.19.3-2 kernel in place by editing IgnorePkg in /etc/pacman.conf, can safely undo that edit now, and pull in an updated kernel with a "pacman -Syu". For full instructions, please see the release notes to version 1.1.5 ([here](https://github.com/sakaki-/archlinux-on-b3/releases/tag/1.1.5)).

The rest of this note has been retained for historical interest; however, the issue is now closed.

### The Issue

Linux kernel 4.0 includes commit [a0b5cd4a](https://github.com/torvalds/linux/commit/a0b5cd4ac2d6542d524d8063961bf914b5df1efa), which unfortunately stops the PCIe bus from working properly on the B3. This, in turn, prevents the WiFi adaptor (which is on this bus, for those B3s which have the hardware installed) from starting up correctly.

The commit has been fixed by [this patch](http://www.spinics.net/lists/arm-kernel/msg413993.html), which is making its way through the usual pipeline into the released kernel. However, until it _is_ released, Arch Linux users should avoid upgrading their kernel (`linux-kirkwood-dt`).

### Live-USB Release 1.1.4

For this reason, I have put out this temporary live-USB release 1.1.4, in which the file `/etc/pacman.conf` contains the following line:
```
IgnorePkg = linux-kirkwood-dt linux-api-headers
```
This will prevent the kernel (or api-headers) being upgraded when you run `pacman -Syu` (which is, as a result, still safe to do, and which will update your userspace packages, as normal, while leaving your kernel untouched, at version 3.19.3-2).

I will post to the "Development" forum of [mybubba.org](http://forum.mybubba.org/index.php) when the fix has made its way into the released (Arch Linux) `linux-kirkwood-dt` kernel. It will then be safe to uncomment the `IgnorePkg` line in `/etc/pacman.conf`, at which point `pacman -Syu` will update your kernel again.

Users of v1.1.3 of the live-USB can easily make this update manually: see the release note [here](https://github.com/sakaki-/archlinux-on-b3/releases/tag/1.1.4).
