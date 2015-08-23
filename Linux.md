#####How to track my Display Manager
Sometimes, it could be confusing for new "Archers" to check which Display Manager they are using for the session. They can try:

`loginctl` to obtain the session, then
`loginctl show-session $sessionId` to see the current DM.


#####How to change my theme for Display Manager
For lxdm, theme setting can be changed under. Be aware of the required theme to be installed before changes made.

`/etc/lxdm/lxdm.conf`

#####Missing optical drive
On one of my old machines, the optical drive was missing. I tried different optical drives, and systems. It turned out, I might have made some changes in the bios settings. For HP Probook 6550b, I reset bios setting to its original state. Then optical drive is detected by the system.. I tried Manjaro & Mint 14.


#####Fixing ibus Chinese input method
I have tried different ways. I might miss some packages when installing ibus. So I installed all the ibus packages. input methods start working.

#####Linux ttys
I came up with this question: What are the differences between tty2, tty6 and gui?? I remember I sometimes tried key binding ctrl + alt + F2/6/7. They give me different interfaces.

#####Better Explanation About /bin /sbin /usr/bin /usr/sbin etc.
- /bin  For binaries usable before the /usr partition is mounted. This is used for trivial binaries used in the very early boot stage or ones that you need to have available in booting single-user mode. Think of binaries like cat, ls, etc
- /sbin Same, but for scripts with superuser (root) privileges required.
- /usr/bin Same as first, but for general system-wide binaries.
- /usr/sbin Same as above, but for scripts with superuser (root) privileges required.

#####Sudoer
There may be a problem for fresh linux installation w/ sudo command. sudo accepts both average users and root. should be able to fix it in /etc/sudoers

sudoer file is the output file. The safe way is to invoke ```visudo```, and add line ```Defaults rootpw```

[Take Control of Your Linux](https://www.garron.me/en/linux/visudo-command-sudoers-file-sudo-default-editor.html)

##### Arch AUR repository
```
$ pacman -Ss base-devel  # check whether the package is installed
$ sudo pacman -S base-devel   # install if necessary
$ mkdir -p ~/temp/AUR/ && cd ~/temp/AUR/$ wget https://aur.archlinux.org/packages/pa/package-query/package-query.tar.gz  # download source tarball
$ tar xfz package-query.tar.gz  # unpack tarball
$ cd package-query
$ makepkg  # create package from source
$ sudo pacman -U package-query*.pkg.tar.xz  # install package - need root privileges
$ wget https://aur.archlinux.org/packages/ya/yaourt/yaourt.tar.gz
$ tar xzf yaourt.tar.gz
$ cd yaourt
$ makepkg
$ sudo pacman -U yaourt*.pkg.tar.xz
```
##### Media Player
- Bomi, a small but amazing app for all kinds of media.
- Audacious, a music player w/o unwanted extra functions.

##### Unetbootin with Windows 7 images
Unetbootin works with most Linux distros; it seems not ntfs compatible. Here is a workaround.

1. Plug in usb drive.
  * If usb drive in logical partition and fat32 and partition flag on lba and boot, go to step 3.
  * Else open GParted, and convert usb drive's as logical partition and the file system into fat32.
2. Change the logical partition on lba flag.
3. Open Unetbootin, and make sure the target partition is available (DO NOT CLOSE Unetbootin OR WRITE IMAGE onto USB partition!).
4. Open GParted, format the target partition into ntfs, and set the partition with boot flag.
5. Back to Unetbootin, write Windows image onto the corresponding partition (the one was fat32, now has become ntfs, Unetbootin does not care)
5. Wait till finish, try to boot into Windows 7

##### LXDM Customization
LXDM is the easiest Display Manager to work on. In default, LXDM resource files are located under /usr/share (so that users can share the common item) [Previous note](#better-explanation-about-bin-sbin-usrbin-usrsbin-etc). LXDM configuration files are located under /etc/lxdm/

The best way is to modify the code via a text editor

##### Mounting via terminal
So it is important to understand how to mount a different partitions in terminal environment. Just in case, one day we need to run Linux server from command prompt. Try this:
```
fdisk -l #for listing all the configured partitions on the disk.
mount /dev/sd$device_name+number /run/media/$path # then partition will be loaded to the directory
```
Umount:
```
umount /run/media/$mounted_folder  #this is quite straightforward.
```
Be aware: you may want to create a folder first, then mount the partition into the folder, otherwise the partition may not be detected by the system.

##### How to set up Apache server
Install Apache
```sudo pacman -S lua openssl libxml2 lynx apache```
Open with preferred text editor
```sudo nano /etc/httpd/conf/httpd.conf```
Comment out 
```#LoadModule unique_id_module modules/mod_unique_id.so```
Restart Apache
```sudo systemctl restart httpd```
Branch from HERE:
if read below message
```
httpd: apr_sockaddr_info_get() failed for droplet1
httpd: Could not reliably determine the server's fully qualified domain name, using 127.0.0.1 for ServerName [DONE]
```
Then change host file 
```sudo nano /etc/hosts``` with ```127.0.0.1       localhost.localdomain   localhost droplet1```
Now restart Apache
```sudo systemctl restart httpd```
Put an index.html file to ```/srv/http/```
Then access apache server via browser (http://localhost). The default index.html page should load.

Retrieve server IP by issuing command ```curl -s icanhazip.com```

##### Set up MySQL server (MariaDB)
Install mysql
```sudo pacman -S mariadb libmariadbclient mariadb-clients```
Start mysql
```sudo systemctl start mysqld```
Finish up
```sudo mysql_secure_installation```
Then choose some selections
```
By default, a MySQL installation has an anonymous user, allowing anyone
to log into MySQL without having to have a user account created for
them.  This is intended only for testing, and to make the installation
go a bit smoother.  You should remove them before moving into a
production environment.

Remove anonymous users? [Y/n] y                                            
 ... Success!

Normally, root should only be allowed to connect from 'localhost'.  This
ensures that someone cannot guess at the root password from the network.

Disallow root login remotely? [Y/n] y
... Success!

By default, MySQL comes with a database named 'test' that anyone can
access.  This is also intended only for testing, and should be removed
before moving into a production environment.

Remove test database and access to it? [Y/n] y
 - Dropping test database...
 ... Success!
 - Removing privileges on test database...
 ... Success!

Reloading the privilege tables will ensure that all changes made so far
will take effect immediately.

Reload privilege tables now? [Y/n] y
 ... Success!

Cleaning up...
```

#####Install PHP
Install PHP
```sudo pacman -S php php-apache```
Open file
```sudo  nano /etc/httpd/conf/httpd.conf```
Copy and paste below code into the above file
```
# Use for PHP 5.x:
LoadModule php5_module       modules/libphp5.so
AddHandler php5-script php
Include conf/extra/php5_module.conf
```
Then test PHP by creating .php file
```
<?php
phpinfo();
?>
```
Then restart Apache server
```
sudo systemctl restart httpd
```
##### enable commands as startup.
```sudo systemctl enable mysqld httpd```

##### remove Apache MySQL PHP
```
sudo systemctl disable mysqld httpd
sudo pacman -R php php-apache
sudo pacman -R mariadb-clients libmariadbclient mariadb

```

##### install nmap