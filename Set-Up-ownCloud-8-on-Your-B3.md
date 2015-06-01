Run the ownCloud 8 [file-hosting system](https://en.wikipedia.org/wiki/File_hosting_service) on your Arch Linux B3!

## Introduction

[ownCloud](https://en.wikipedia.org/wiki/OwnCloud) is an open-source file-hosting system, providing functionality similar to Dropbox. Version 8 is easily installed on your Arch Linux B3 (following these instructions, it should take less than an hour, end-to-end).

## Prerequisites

This guide assumes you currently have your B3 booted from version >= 1.1.3 of my Arch Linux live-USB (or from HDD, if you have already opted to install permanently).

## Instructions

Once your B3 is up, from a PC on the same subnet, log into it as root, via `ssh`, per the instructions on the project's [GitHub page](https://github.com/sakaki-/archlinux-on-b3).

Now, the first thing we need to do is a full system update (to avoid issues with ['partial upgrades'](https://wiki.archlinux.org/index.php/pacman#Partial_upgrades_are_unsupported)). Issue:
```
[root@archb3 ~]# pacman -Syu
  (confirm when prompted)
```
If this warns you that your kernel (`linux-kirkwood-dt`) has been upgraded, then when the process completes, power down your B3 (press and hold the rear button for 5 seconds, then wait for the light to go out), and then reboot from the live USB (or from HDD, if you have already opted to install permanently), so that you are running the newly updated kernel. Log in again via `ssh`. If your kernel didn't need to be updated, however, just keep going, there's no need to reboot.

Next, we'll load all the necessary packages (LAMP stack, ownCloud etc.). I'm going to assume in the following that you want:
* to use `apache` (2) as the web server,
* to use `sqlite` as the database, and
* that you need a self-signed certificate for HTTPS.

Obviously, adapt as necessary (use [this Arch Linux wiki page](https://wiki.archlinux.org/index.php/Owncloud) to guide you if you want to make changes). Issue:
```
[root@archb3 ~]# pacman -S owncloud php-intl php-mcrypt sqlite php-sqlite apache php-apache php-apcu
  (confirm when prompted)
```

Now we need to set up the various configuration files. First, php. Issue:
```
[root@archb3 ~]# nano -w /etc/php/php.ini
```
and _uncomment_ (by removing the leading semicolon) the following lines in the file (leaving the other lines in the file unchanged):
```
extension=bz2.so
extension=gd.so
extension=iconv.so
extension=intl.so
extension=mcrypt.so
zend_extension=opcache.so
extension=openssl.so
extension=pdo_sqlite.so
extension=sqlite3.so
extension=xmlrpc.so
extension=zip.so
```
Save and exit `nano`.

Next, ensure data caching is on. Issue:
```
[root@archb3 ~]# nano -w /etc/php/conf.d/apcu.ini
```
and _uncomment_ the following line so it reads:
```
extension=apcu.so
```
Save and exit `nano`.

Next, copy the provided baseline ownCloud 8 server configuration into place:
```
[root@archb3 ~]# cp /etc/webapps/owncloud/apache.example.conf /etc/httpd/conf/extra/owncloud.conf
```

Next, we'll want to modify this so that it can service `https` requests. Issue:
```
[root@archb3 ~]# nano -w /etc/httpd/conf/extra/owncloud.conf
```
and _add_ the following lines to the end of the file:
```
<VirtualHost 192.168.1.129:443>
    ServerName foofarm.com:443
    SSLEngine on
    SSLCertificateFile /etc/httpd/conf/server.crt
    SSLCertificateKeyFile /etc/httpd/conf/server.key
    ServerAdmin foo@foofarm.com
    DocumentRoot /usr/share/webapps/owncloud
    ErrorLog /var/log/httpd/owncloud.foo.info-error_log
    CustomLog /var/log/httpd/owncloud.foo.info-access_log common
</VirtualHost>
```
Obviously, if you have changed the wan (eth0) address of your B3 from 192.168.1.129, substitute this in the above.

Also, if you have a real name (for example, myserver.com), subsitute this for 'foofarm.com' (and you can also change the port 80 VirtualHost data above in the file too, if you like). If you are just testing locally, the above will work fine (provided only that the IP address is correct).
When done, save and exit `nano`.

We don't have a self-signed certificate yet for the site, so let's generate that now (per [these Arch Linux notes](https://wiki.archlinux.org/index.php/Apache_HTTP_Server#TLS.2FSSL)). Issue:
```
[root@archb3 ~]# pushd /etc/httpd/conf
[root@archb3 conf]# openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out server.key
[root@archb3 conf]# chmod 600 server.key
[root@archb3 conf]# openssl req -new -sha256 -key server.key -out server.csr
```
Here, you will be prompted to enter various fields. For a test system, it really doesn't matter what you put, but in a production system, you'd need to ensure at least that Common Name matches your domain name; also, be sure to just leave the challenge password blank when asked for it, or else your certificate won't be usable by `apache`. See e.g. [these notes](http://www.akadia.com/services/ssh_test_certificate.html) for more details.

With that done, continue as follows:
```
[root@archb3 conf]# openssl x509 -req -days 3650 -in server.csr -signkey server.key -out server.crt
[root@archb3 conf]# popd
```

Now we can set up `apache`'s configuration file appropriately. Issue:
```
[root@archb3 ~]# nano -w /etc/httpd/conf/httpd.conf
```
and _uncomment_ the following lines (remove the leading #, in this case), so they read:
```
LoadModule socache_shmcb_module modules/mod_socache_shmcb.socode
LoadModule ssl_module modules/mod_ssl.so
LoadModule rewrite_module modules/mod_rewrite.so
Include conf/extra/httpd-ssl.conf
```
Still in this file, deselect the `mpm_event_module`, by _commenting_ out the relevant line so it reads:
```
#LoadModule mpm_event_module modules/mod_mpm_event.so
```
then add the following line afterwards, so you now have:
```
#LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule mpm_prefork_module modules/mod_mpm_prefork.so
```
Finally, scroll down to the end of the file, and _add_ the following lines:
```
#
# PHP is an HTML-embedded scripting language which attempts to make it
# easy for developers to write dynamically generated webpages.
#
<IfModule prefork.c>
  LoadModule php5_module modules/libphp5.so
</IfModule>
<IfModule worker.c>
  LoadModule php5_module modules/libphp5-zts.so
</IfModule>

Include conf/extra/owncloud.conf
Include conf/extra/php5_module.conf
```
Leave the rest of the file as-is. Save and exit `nano`.

Nearly there! We next have to ensure that we have at least one of the locales that ownCloud requires. Issue:
```
[root@archb3 ~]# nano -w /etc/locale.gen
```
and _uncomment_ the following line (remove the leading #), so it reads:
```
en_US.UTF-8 UTF-8
```
Save and exit `nano`. Then issue:
```
[root@archb3 ~]# locale-gen
```

Next, we need to make sure that ownCloud has appropriate access rights; issue:
```
[root@archb3 ~]# chown -R http:http /usr/share/webapps/owncloud/
```

And that's it, ready to try it out! Start `apache`:
```
[root@archb3 ~]# systemctl start httpd
```

If that completes without errors (it should), then on the PC on which you have `ssh`'d into your B3, open a web browser, and navigate to "https://192.168.1.129" (obviously, if you have used a different address for your B3's wan port, use that instead here). Your web browser will probably issue some sort of security warning at this point, stating the certificate does not match the address, is self-signed etc., which of course is true, as we just generated it with spurious data (of course, if you used a real certificate, rather than generating it, then you won't get any warnings). Allow your browser to continue to the site (you may need to add a security exception, if using Firefox - you'll be prompted to do this). Ensure that javascript is enabled in your web browser too, since ownCloud needs it.

OK, you should then get to an initial setup page visible in your browser, something like the below (incidentally, in case of problems with https, you can navigate to the unsecured page, "http://192.168.1.129", which should also work):
![Login panel for ownCloud](https://raw.githubusercontent.com/sakaki-/resources/master/excito/b3/ownCloud_login.png)

You can (apparently) ignore the 'error' about 32-bit php: see [this post](https://forum.owncloud.org/viewtopic.php?t=27360) for example.

Enter a username and password, and click on 'Finish setup'. ownCloud will do its stuff for a bit, and after that, you should be in:
![ownCloud main page](https://raw.githubusercontent.com/sakaki-/resources/master/excito/b3/ownCloud_running.png)

That's it. Obviously, in a production system, you'd want to set up a firewall, put the thing in a container or at least a chroot, take more care with your VirtualHosts etc etc. But hopefully this gives you the pointers you need to get started.

## Additional Points

if you want your web server (and ownCloud) to come up automatically after a reboot, remember to issue:
```
[root@archb3 ~]# systemctl enable httpd
```

Also, if you get the system working as you like it on the live-USB, and want to install it to your hard drive, you can do so easily (simply follow [these instructions](https://github.com/sakaki-/archlinux-on-b3#hdd_install) on the GitHub page). All the configuration work you have done will be copied over to the HDD.

