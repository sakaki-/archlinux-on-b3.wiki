Set up your Arch Linux B3 as a WiFi Gateway Server!

> **Important** - this is now the 'shipped' configuration, as of version 1.2.0 of the Arch Linux live-USB. However, it is retained here for reference.

## Introduction

In the original Excito B3, probably the most widely used setup is 'Router + Firewall + Server' (see the manual, [here](http://download.excito.net/web/B3/B3-UM-eng.pdf), page 7 ff.). In this tutorial, we'll replicate a similar networking configuration under Arch Linux.

We're going to be aiming for the following (which you can easily adapt to meet your own requirements):

![B3 as WiFi Gateway Server](https://raw.githubusercontent.com/sakaki-/resources/master/excito/b3/arch_b3_gateway_server.png)

Specifically:
* Your B3 will be connected via DHCP to your external router (ADSL, cable or whatever).
* The B3 will then provide a (firewall secured) internal network, via its WiFi adaptor and the **lan** (`eth1`) interface.
 * The B3 will provide DHCP addresses to clients that connect (whether by WiFi or ethernet) in the range 192.168.50.151-192.168.50.200. Connected clients will be able to browse the web etc.
 * The B3 will use Google's public DNS on 8.8.8.8, but clients will see 192.168.50.1 as the DNS address.
 * Instructions for those with no WiFi on their B3 will also be given.
* You will be able to run services on your B3 (for example, [ownCloud](https://github.com/sakaki-/archlinux-on-b3/wiki/Set-Up-ownCloud-8-on-Your-B3)) and make these available to clients on the lan, and (with port-forwarding in your external router) to users on the internet (wan).

You can, obviously, adapt any of the above specifics to suit your own requirements.

###Acknowledgement
This guide has been largely based on [this very helpful article](http://wiki.excito.com/w/index.php?title=Running_Arch_Linux#I_have_Arch.2C_now_what.3F) from the [excito.com](http://wiki.excito.com/w/index.php?title=Main_Page) wiki.

> **Important** - it is **not** recommended to rename your B3's `eth0` or `eth1` interfaces via udev rules. That's because we `kexec` the archlinuxarm kernel, so the ethernet adaptor MACs, which are normally set up by U-Boot, are set by the `setethermac@.service` instead. This service expects to find the original names, and, if it fails to run, the MACs will not be properly initialized, and `netctl` will fail.
> You _can_ safely rename the WiFi adaptor (initially, `wlp1s0`) via a udev rule, if you like (and indeed we will do so below).

## Prerequisites

This guide assumes you currently have your B3 booted from version >= 1.1.3 of my Arch Linux live-USB (or from HDD, if you have opted to install permanently), and are currently `ssh`'d in on the **wan** port.

## Is this Configuration Appropriate for You?

The set-up described in this note is not appropriate for all user configurations. If you are simply using your B3 as a 'leaf' server, connected to your local network by one of its Ethernet ports, and are content to rely on your ADSL (or cable, or similar) router for WiFi and firewall services, then the 'stock' configuration from the live-USB may well be sufficient for you.

## Instructions

The first thing we need to do is a full system update (to avoid issues with ['partial upgrades'](https://wiki.archlinux.org/index.php/pacman#Partial_upgrades_are_unsupported)). Issue:
```
[root@archb3 ~]# pacman -Syu
  (confirm when prompted)
```
If this warns you that your kernel (`linux-kirkwood-dt`) has been upgraded, then when the process completes, power down your B3 (press and hold the rear button for 5 seconds, then wait for the light to go out), and then reboot (if running from the USB, remember to press the rear button when applying power) so that you are running the newly updated kernel. Log in again via `ssh`. If your kernel didn't need to be updated, however, just keep going, there's no need to reboot.

### Install Necessary Packages

Next, we'll install the necessary packages. We will use:
* [`shorewall`](https://wiki.archlinux.org/index.php/Shorewall) as the firewall (front-end),
* [`dnsmasq`](https://wiki.archlinux.org/index.php/Dnsmasq) to provide the DHCP and DNS services on the lan side,
* [`hostapd`](https://wiki.archlinux.org/index.php/Software_access_point#Wi-Fi_Link_Layer) to manage the B3's WiFi adaptor as an access point,
* [`bridge-utils`](https://wiki.archlinux.org/index.php/Network_bridge#With_bridge-utils) for tools to let us bridge the lan (`eth1`) and WiFi (`wlp1s0`) interfaces together.

> The live-USB image already has the `haveged` entropy daemon installed.

Let's install those now. Issue:
```
[root@archb3 ~]# pacman -S shorewall dnsmasq hostapd bridge-utils
  (confirm when prompted)
```
> If your B3 has no WiFi adaptor, you can omit `hostapd` here.

### Set up Network Interfaces

If you have any `netctl` profiles enabled, disable them now, for example:

```
[root@archb3 ~]# netctl disable wan
[root@archb3 ~]# netctl disable lan
[root@archb3 ~]# systemctl disable netctl-auto
[root@archb3 ~]# systemctl disable netctl
```
Also, ensure that the `copynetsetup` service is disabled:
```
[root@archb3 ~]# systemctl disable copynetsetup
```

Next, create a `systemd` network file for `eth0` (the B3's wan port). Issue:

```
[root@archb3 ~]# nano -w /etc/systemd/network/eth0.network
```
and place the following text in that file, to specify that we want to use IPv4 DHCP (you can also specify a fixed IP address and routing details here if you wish, see [here](https://wiki.archlinux.org/index.php/systemd-networkd#network_files) for details):
```
[Match]
Name=eth0

[Network]
DHCP=ipv4
```
Save and exit `nano`. Now specify our bridge interface, `br0`:

```
[root@archb3 ~]# nano -w /etc/systemd/network/br0.netdev
```
and place the following text in that file:
```
[NetDev]
Name=br0
Kind=bridge
```
Save and exit `nano`. Next create the interface file for this, specifying a static IP address. Issue:
```
[root@archb3 ~]# nano -w /etc/systemd/network/br0.network
```
and place the following text in that file:
```
[Match]
Name=br0
 
[Network]
Address=192.168.50.1/24
```
Save and exit `nano`. Finally in this section, specify that the `eth1` interface (the B3's lan port) should belong to the `br0` bridge. Issue:
```
[root@archb3 ~]# nano -w /etc/systemd/network/eth1.network
```
and place the following text in that file:
```
[Match]
Name=eth1

[Network]
Bridge=br0
```
Save and exit `nano`.

Next, we must ensure that the B3's ethernet MACs have been defined before networking starts. Issue:
```
[root@archb3 ~]# nano -w /etc/systemd/system/setethermac\@.service
```
and edit the `Before=` line, so it reads:
```
Before=network-pre.target
```
Save, and exit `nano`.

## Setting up the WiFi Adaptor as an Access Point

Next, we'll need to configure the B3's wifi adaptor as a [software access point](https://wiki.archlinux.org/index.php/Software_access_point). We use `hostapd` for this.

> Users with no WiFi adaptor in their B3 should skip this step.

I'm going to assume you want an SSID (WiFi network name) of "b3" and a passphrase of "changeme" (obviously, **please don't** use these verbatim!).

Issue:
```
[root@archb3 ~]# nano -w /etc/hostapd/hostapd.conf
```
and place the following text (adapted appropriately for your situation) in that file:
```
ssid=b3
# Use one of the following two lines; note, DO NOT quote wpa_passphrase
wpa_passphrase=changeme
#wpa_psk=<generated by "wpa_passphrase <SSID> <password>">
interface=wan
bridge=br0
auth_algs=1
country_code=GB # Unlock channels for your country, here UK
channel=7       # Channel to use, select as appropriate
driver=nl80211
ieee80211d=1
hw_mode=g
logger_stdout=-1
logger_stdout_level=2
max_num_sta=5
rsn_pairwise=CCMP
wpa=2
# you can set WPA-PSK-SHA256 below, but iPads won't like it if you do
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP CCMP
rsn_pairwise=CCMP
```
(You can find more details about the settings [here](https://wireless.wiki.kernel.org/en/users/documentation/hostapd) and [here](http://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf)). Save, and exit `nano`.

Do not `systemctl enable` the service yet, we will do that later.

Note that by default the name of the B3's WiFi adaptor will *not* be `wlan0`, but `wlp1s0`. To fix this, we need a `udev` rule. Issue:
```
[root@archb3 ~]# nano -w /etc/udev/rules.d/70-net-name-use-custom.rules
```
and place the following text in that file:
```
# rename wifi interface (if adaptor present) to wlan0
SUBSYSTEM=="net", ACTION=="add", DRIVERS=="ath9k", NAME="wlan0"
```
Save and exit `nano`.

## Rebooting

You should need to restart your B3, to test (if you have a WiFi-enabled box) that the `udev` rule worked correctly, and that the wired interfaces have been correctly configured (note that WiFi etc will not be working yet).

**Before** restarting, ensure that the necessary `systemd` networking services will come up on boot:
```
[root@archb3 ~]# systemctl enable systemd-networkd
[root@archb3 ~]# systemctl enable systemd-resolved
```

With that done, power off your B3, then ensure that the wan port is connected to your local network, and the lan port is connected to your PC from which you wish to log in. Restart your B3, and then log in as root from this PC:
```
$ ssh root@192.168.50.1
```
(You will probably need to temporarily configure your PC's Ethernet interface to a fixed IP address, for example, 192.168.50.2, netmask 255.255.255.255, to be able to connect. Once everything is up and running, DHCP will be running on this port. Note that your PC will _not_ have Internet connectivity (via this Ethernet connection at any rate) until the configuration is finished, but you _should_ be able to log in via `ssh`.)

## Providing DHCP and DNS Services on the lan

We want machines connecting to the B3 (via `br0`, which you will recall covers both the lan port (`eth1`) and the WiFi adaptor (`wlp1s0`)) to be allocated addresses via DHCP. We'll also provide DNS from the B3 (which will itself use 8.8.8.8). To do this, we will set up `dnsmasq`. Issue:
```
[root@archb3 ~]# nano -w /etc/dnsmasq.conf
```
and add the following to the end of the file, as the only uncommented lines:
```
# be a good citizen
domain-needed
bogus-priv
filterwin2k
# prevent wildcard matching
listen-address=192.168.50.1
bind-interfaces
# disables dnsmasq reading any other files
# like /etc/resolv.conf for nameservers
no-resolv
# here is the explicit nameserver WE will use (Google)
# (clients will get 192.168.50.1)
server=8.8.8.8
# Interface to bind to
interface=br0
# Specify starting_range,end_range,lease_time
dhcp-range=192.168.50.151,192.168.50.200,12h
```
Again, adapt as required (see comments in the file itself for explanations of the various options available). Save, and exit `nano`.

We won't want this service to start until the bridge interface is up, so we need to modify the service's unit file. Issue:
```
[root@archb3 ~]# cp /usr/lib/systemd/system/dnsmasq.service /etc/systemd/system/
[root@archb3 ~]# nano -w /etc/systemd/system/dnsmasq.service
```
and then edit this version of the file, so that it now has two `ExecStartPre` lines, as follows:
```
ExecStartPre=/usr/bin/dnsmasq --test
ExecStartPre=/usr/lib/systemd/systemd-networkd-wait-online --interface=br0 --timeout=30
```
Save and exit `nano`.

Do not `systemctl enable` the service yet, we will do that later.

Finally, place your local hostname into the `/etc/hosts` file, so that `dnsmasq` can serve it (this allows users to e.g. `ssh` to `root@archb3`, rather than `root@192.168.50.1`). Issue:
```
[root@archb3 ~]# nano -w /etc/hosts
```
and add the following lines (modify to reflect your machine's hostname):
```
# our local machine's br0 address (will be picked up by dnsmasq)
192.168.50.1    archb3
```
Save, and exit `nano`.

## Setting up the Firewall and Network Address Translation (NAT)

Next, we will set up the `shorewall` firewall (a convenient interface to iptables / netfilter). Amongst other things, this will allow hosts on the lan side of the B3 to access the external internet.

Begin by copying across the two-interface configuration files for `shorewall`: issue:
```
[root@archb3 ~]# cp /usr/share/doc/shorewall/Samples/two-interfaces/* /etc/shorewall/
```

Next, we need to modify certain of the files in the `/etc/shorewall` directory to configure our system. Begin with the zone maps.
> You can look at the 'annotated' version of these files to get information on options are available. For example, to get more details about `/etc/shorewall/interfaces`, look in `/etc/shorewall/interfaces.annotated`. The [shorewall home page](http://shorewall.net/index.html) is also a useful resource.

Issue:
```
[root@archb3 ~]# nano -w /etc/shorewall/interfaces
```
And edit the bottom lines, so they read:
```
#ZONE	INTERFACE       OPTIONS
net     eth0            tcpflags,nosmurfs,routefilter,logmartians,sourceroute=0
loc     br0             dhcp,tcpflags,nosmurfs,routefilter,logmartians
```
NB, if you are using DHCP, rather than a fixed address (like 192.168.1.129) for your B3's wan (`eth0`) interface, then use the following instead:
```
#ZONE	INTERFACE       OPTIONS
net     eth0            dhcp,tcpflags,nosmurfs,routefilter,logmartians,sourceroute=0
loc     br0             dhcp,tcpflags,nosmurfs,routefilter,logmartians
```
In ether case save, and exit `nano`. (Even if you have no WiFi adaptor on your B3, it is fine to use the bridge interface.)
> This file defines two **zones**: the first, `net`, is used to represent the 'outside' internet, and is mapped to the interface `eth0` (which is the wan port on the B3, connected to your external router). The second, `loc`, is mapped to the (bridge) interface `br0`, and thereby to the underlying `eth1` (lan) and `wlp1s0` (WiFi) interfaces. It is used to represent the 'internal' network.

Next, we'll edit the policy file, to ensure that the B3 itself can access the internet (the default version of the file will only allow traffic from `loc`->`net`, and associated replies). Issue:
```
[root@archb3 ~]# nano -w /etc/shorewall/policy
```
and modify the bottom of that file so it reads:
```
#SOURCE         DEST            POLICY          LOG LEVEL       LIMIT:BURST

$FW             net             ACCEPT
loc             net             ACCEPT
net             all             DROP            info
# THE FOLLOWING POLICY MUST BE LAST
all             all             REJECT          info
```

The default masquerading setup defined in `/etc/shorewall/masq` is fine as is.

Next, we need to instruct which hosts are accessible when the firewall is stopped. Issue:
```
[root@archb3 ~]# nano -w /etc/shorewall/stoppedrules
```
and modify the lines at the bottom of that file so they read:
```
#ACTION         SOURCE          DEST            PROTO   DEST            SOURCE
#                                                       PORT(S)         PORT(S)
ACCEPT          br0             -
ACCEPT          -               br0
ACCEPT          eth0            -
ACCEPT          -               eth0
```
Save, and exit `nano`.

Now we need to enable any specific services we want made accessible on the firewall. Issue:
```
[root@archb3 ~]# nano -w /etc/shorewall/rules
```
and add, or uncomment, any services you want available. For example, we need to ensure that DNS requests from the `loc` zone to the firewall (the B3) are allowed, so add the following lines to the bottom of the file:
```
#	Accept DNS connections from local network to the firewall
#
DNS(ACCEPT)     loc             $FW
```
You may also want to allow `ssh` in on the wan port (`eth0`) (it is up to you - by default, `ssh` will only be allowed from hosts in the `loc` zone (lan port and WiFi)); to do so (assuming connection on the default port 22), add the following lines to the end of the file:
```
#	Accept SSH connections from the net for administration
#
SSH(ACCEPT)     net             $FW
```
> You can also change the port if you need to, although it is probably easiest the leave it as the default (port 22) on your B3, and use port-mapping / forwarding on your external router.

> Please also remember, that you'll need to use the `br0` interface's IP address when `ssh`-ing in to the B3 from the `loc` zone (so e.g., `ssh root@192.168.50.1`, for the interface parameters assumed in this tutorial).

Add any additional services you need to expose (such as HTTP, HTTPS, etc.)
> If you are running e.g. a web server, on your B3, remember that you need to add rules for _both_ the external zone (`net`) _and_ the lan zone (`loc`), as appropriate. There is no default access to all services for hosts in `loc`. Remember also to add port forwarding rules for these services on your external router (if they are to be visible on the external internet).

> Also, remember that your VirtualHosts (if using the `apache` web server), and similar, must bind to _both_ the B3's external (`eth0`) address (192.168.1.129, in our example) _and_ the B3's bridge (`br0`) address (192.168.50.1, in our example), for the service to be visible both on the external and lan side. 

When done, save, and exit `nano`.

Finally, we need to ensure `shorewall` will be enabled on boot. Issue:
```
[root@archb3 ~]# nano -w /etc/shorewall/shorewall.conf
```
and edit the below option so it reads:
```
STARTUP_ENABLED=Yes
```
If you are not intending to set up any _external_ IPv6 services on your B3, it is also safest to edit the following option in the same file, viz.:
```
DISABLE_IPV6=Yes
```
(This will still allow local IPv6 traffic.) Save, and exit `nano`.

However, **do not** `systemctl enable` (or start) the firewall yet. We'll do that next, during testing. If the firewall is wrong, you could end up locked out of your B3, so we need to proceed with caution.

## Testing

Assuming you are running a live-USB system with the default network configuration, you should be able to start up the various services now, to check they work. Issue:

```
[root@archb3 ~]# systemctl start hostapd
```
If that works ok, you should be able to see the `b3` WiFi network is available now. However, it will have no DHCP, so let's start that next:
```
[root@archb3 ~]# systemctl start dnsmasq
```
You should now be able to connect to your b3 (either via the lan (`eth1`) port, or WiFi) successfully. However, attempts to browse to the internet via this new connection will fail. Start the firewall:
```
[root@archb3 ~]# systemctl start shorewall
```
Now check that your connected device (e.g. an iPad, or whatever) can browse the web successfully. You should also check that you can still log in, via `ssh` to your B3: this is **very important** - do **not** close your original `ssh` connection, test using a fresh connection, with the original one still open, so that you can `systemctl stop shorewall` if something is wrong.

## Enabling
When you are happy that all is working correctly, set the services up to start on boot:
```
[root@archb3 ~]# systemctl enable hostapd
[root@archb3 ~]# systemctl enable dnsmasq
[root@archb3 ~]# systemctl enable shorewall
```

OK, time to commit. Reboot your B3 (if running from the live-USB (rather than an internal HDD install), it's easiest to power the machine off, then reboot, remembering to press the rear button during initial power-on). Log back in via `ssh`, and check the system logs to ensure everything went smoothly. If so, congratulations, your networking setup is complete!

If you are currently booting off the USB, all of this network setup will be copied across to the internal HDD, should you later choose to install (as detailed [here](https://github.com/sakaki-/archlinux-on-b3#hdd_install)). 

> If you end up locked out of your B3 (due to firewall issues, for example), remember that it is reasonably easy to disable a `systemd` service from the 'outside' - you just need to remove the appropriate symbolic link (most commonly, in the directory `/etc/systemd/system/multi-user.target.wants/`, or, for `shorewall`, in the directory `/etc/systemd/system/basic.target.wants/`). You can either mount your disk (USB or internal HDD, as appropriate) on a separate linux box and make the change there, or, boot your B3 from a fresh copy of the live-USB, then mount the disk and make the change. Use the `unlink` command for safety when deleting links in this manner. Then unmount, and reboot your B3 as normal (from the just-modified USB or HDD). You should find that the `systemd` service in question is disabled now.