**Limit CPU without having to install a 3rd party application**  
echo 2000000 | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_max_freq

***

**Website Root Folder Update Procedure**  
sudo chown -R www-data:www-data /var/www/html/wigapp

sudo find /var/www/html/wigapp -type f -exec chmod 664 {} \;

sudo find /var/www/html/wigapp -type d -exec chmod 775 {} \;

sudo chgrp -R www-data /var/www/html/wigapp/storage /var/www/html/wigapp/bootstrap/cache

sudo chmod -R ug+rwx /var/www/html/wigapp/storage /var/www/html/wigapp/bootstrap/cache

***

**MySQL DB Dump**  
cd /xampp/mysql/bin

mysqldump -h localhost -p -u root db_name > ~/db_name_backup_2016-10-26.sql

***

**Screen Tearing Fix**  
sudo nano /usr/share/X11/xorg.conf.d/20-intel.conf

Section "Device"
   Identifier  "Intel Graphics"
   Driver      "intel"
   Option      "TearFree"    "true"
EndSection

***

**DNS Server Fix**  
sudo nano /etc/resolvconf/resolv.conf.d/head
8.8.8.8
8.8.4.4

sudo nano /etc/resolvconf/resolv.conf.d/base
8.8.8.8
8.8.4.4

sudo resolvconf -u

sudo service network-manager restart

***

**Ubuntu 16.04+ Error/Corrupt/Black Screen Fix [Part 1 of 2]**  

Problem: You got a black screen in place of the friendly graphical login screen at the end of the Linux Mint boot sequence.

Display misbehaving presentation includes:

1. Blinking cursor at top-left corner
1. Centered garbled lines of colorful squares
1. A plain black screen (but this may be related to other issues)
1. A kind but sticky message that X11 has re-started n times in n minutes
1. The Linux Mint rotating 'in process' icon

Don't tell me why but I have found this issue in several installations or reinstallations of Linux Mint (and other distributions) in previously working systems. It is related to failed detection of hardware, or by upgraded drivers (nouveau, spring 2011). Current video cards are willing to generate resolutions/frequencies over your monitor's capabilites.

You will end your first install (and/or reboot procedure), with a black screen after several normal messages or disk activity just before getting the normal user prompt  (it will never come out).

It may even happen with the installation CD/DVD of some new distributions (Mint Mate 16, 17)

You will notice that the computer is working fine as it reboots gracefully if you click [Ctrl]+[Alt]+[Del] meaning that you have a working system but with a video problem. It mimicks a computer hanged (dead) but is not the case !

If the monitor is smart enough it will complain about wrong frequency or no signal. 

Here is a simple and short fix that will allow to boot and configure the system from a graphical user interface (In Linux Mint will be Gnome).

1. Reboot and wait to see the initial boot screen of GRUB with a list of operating systems. Tap a cursor key to avoid automatic boot.
1. Select your choice (pe. LInux Mint) with the cursor and then press the [tab] key to get the full boot grub commad line. Don't be afraid: is a long command. Avoid modifying it.
1. Go to the line starting with the word linux and ending with the words: quiet splash
1. Add one of the following '????.modeset=0' parameter at the end of the long grub command line as is (type 1 space before). Use the parameter related to the brand or chipset of your video card . pe.: use nouveau  or nvidia for nvidia based cards (proprietary driver, just nv in some linux distributions, nouveau driver is the default in Mint) ), use radeon for amd/ati cards, i915 for intel based motherboards, ,,,  These are the most common examples.

   1. **nvidia.modeset=0**
   1. **nouveau.modeset=0**
   1. **radeon.modeset=0**
   1. **i915.modeset=0** 
   1. **r128.modeset=0**  (for very old ati rage 128 cards...)
   1. If you don't know the brand you may use just one word:   **nomodeset**
   1. You will find the full range of drivers and more info at Xorg.org wiki

1. Press [Ctrl]+[X] to boot with this added parameter. This parameter will not be saved, just used in this single boot and nothing is damaged. To cancel without changes press [Esc].
1. Hopefully, the system will boot into a default graphical environment and you will be able to install/reinstall driver or configuration packages. In my case I solved my issues in a old nvidia cards (Quadro NVS 280 and geforce 7300LE) using a legacy nvidia 96 or 173 drivers, respectively, in place of nouveau. And nvidia-settings package.
1. Desperate Mode. If you cannot get a graphical user interface with this parameter and/or an 'Monitor frequency error'  there is an alternate way (as always in linux). This situation may happen if you have replaced your video card, or the the driver needs additional parameters (I suffered it with a intel chipset)
   1. Use a lower resolution but highly compatible vesa driver. In the same line described in step 3 add this second video 
      * mode parameter (grub_gfxmode=). You may use one of them
      * grub_gfxmode=1280x1024x24      (in most large modern monitors) 
      * grub_gfxmode=1024x768x16        (1024x768 is safer in older or smaller systems)
      * Many other settings are possible as: grub_gfxmode=vesa  (...or vga)
1. **For those brave enough, more detailed help may be found at** [Grub2 help in Ubuntu](https://help.ubuntu.com/community/Grub2)

**(Solved) Update 2014: My Mint Mate LTS 17.0 re-install (Nvidia Quadro FX1400** dual monitor 19'' 1280x1024x24)

1. Let any Linux distribution 'mature': I waited 1 month before installing this new Mint version. Mate is just for me, and I will try to stick to this LTS. Live is too short to re-install too many times.
1. Black screen or color squares in the first boot after install. Only able to run a 'text' login with nomodeset. Many restarts tried, but Nouveau was taking control over display even after blacklisting it in /etc/modprobe.d/blacklist.conf: Ough!
1. Solution as in this tutorial:
1. While system booting menu (Grub) type e to edit the first grub line (Linux Mint ...)
1. add to the linux parameters line 2 flags:  nomodeset  grub_gfxmode=1280x1024x24
1. You will boot with a Linux command line. Don't be annoyed by error screens. Keep calm.
1. Just in case (Linux is still maturing) update your system to get last fixes (this is the first run of the recent distribution !). Just do it.
   1. apt-get update
   1. apt-get upgrade
1. Install nvidia propietary drivers: apt-get install nvidia-304 (the newest version supported by my 'oldie' card)
1. Accept installation
1. Just reboot.
1. Done (it has autodeleted my custom xorg.conf file, that I copied from a pendrive: not really needed)
1. Dual monitor running fine with nvidia propietary drivers. Again, what's up with nouveau ?

Source: https://community.linuxmint.com/tutorial/view/842

***

**Ubuntu 16.04+ Error/Corrupt/Black Screen Fix [Part 2 of 2]**  

When the GRUB boot menu appears : Highlight the Ubuntu menu entry and press the E key.
Add the nouveau.modeset=0 parameter to the end of the linux line ... Then press F10 to boot.

When the login screen appears press Ctrl+Alt+F1.

Enter your user name and password.

Identify your NVIDIA graphics hardware by executing:

lspci -k | grep -EA2 'VGA|3D'

Uninstall every NVIDIA related software by executing:

sudo apt-get purge nvidia*  
sudo reboot
When the GRUB boot menu appears : Highlight the Ubuntu menu entry and press the E key.
Add the nouveau.modeset=0 parameter to the end of the linux line ... Then press F10 to boot.

When the login screen appears press Ctrl+Alt+F1.

Enter your user name and password.

Install the NVIDIA drivers by executing:

sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt-get update
sudo apt-get install nvidia-*
sudo reboot  
Note 1:

As you did not provide any information about your NVIDIA graphics card check drivers versions.
Replace * with the latest stable main version number (e.g. 355) that supports your NVIDIA GPU.

Note 2:

When you have switchable graphics cards install nvidia-prime (NVIDIA Optimus support) as well.

Note 3:

If you ever have had bumblebee installed before to switch between graphics - also remove this.

Source: https://askubuntu.com/questions/697389/blank-screen-ubuntu-15-04-update-with-nvidia-driver-nomodeset-does-not-work

***

**Steps to Prepare Ubuntu Server for Laravel Project**  

sudo apt-get update

sudo apt-get install apache2

sudo systemctl status apache2

sudo apt-get install mysql-server
	enter root//root

sudo apt-get update

sudo apt-get install php7.0-mysql php7.0-curl php7.0-json php7.0-cgi php7.0 libapache2-mod-php7.0

Optional
sudo apt-get install phpmyadmin
	select apache2
	enter password for database's administrative user

sudo apt-get install git

sudo apt-get install curl

While you're in ~/
curl -sS https://getcomposer.org/installer | php

sudo mv composer.phar /usr/local/bin/composer


You can skip this part and continue to the 000-default.conf file edit
go to html folder (/var/www/html) and type:
composer create-project laravel/laravel --prefer-dist
sudo chmod 777 /var/www/html/laravel/storage




sudo a2enmod rewrite
OR type this in sudo nano /etc/apache2/sites-available/000-default.conf
OR both. Not sure...

<Directory /var/www/html/wigapp/public>
	Options Indexes FollowSymLinks Multiviews
	AllowOverride All
	Order allow,deny
	allow from all
</Directory>

<Directory /var/www/html/wigapp/public>
	Allowoverride All
</Directory>







Now try to create a 2nd wigapp folder in /var/www/html/ and do this:






***

**Steps to Prepare Ubuntu Server for Laravel Project [Part 2]**  

Just to state the obvious for anyone viewing this discussion.... if you give any of your folders 777 permissions, you are allowing ANYONE to read, write and execute any file in that directory.... what this means is you have given ANYONE (any hacker or malicious person in the entire world) permission to upload ANY file, virus or any other file, and THEN execute that file...

IF YOU ARE SETTING YOUR FOLDER PERMISSIONS TO 777 YOU HAVE OPENED YOUR SERVER TO ANYONE THAT CAN FIND THAT DIRECTORY. Clear enough??? :)

What bashy says above is absolutely correct, although not totally complete.

The NORMAL way to set permissions is to have your files owned by the webserver:

********************************************************************************
    sudo chown -R www-data:www-data /path/to/your/root/directory
********************************************************************************

if you do that, the webserver owns all the files, and is also the group, and you will have some problems uploading files or working with files via FTP, because your FTP client will be logged in as you, not your webserver, so add your user to the webserver user group:

********************************************************************************
  sudo usermod -a -G www-data ubuntu
********************************************************************************

Of course, this assumes your webserver is running as www-data (the Homestead default), and your user is ubuntu (it's vagrant if you are using Homestead.

Then you set all your directories to 755 and your files to 644... SET file permissions

********************************************************************************
sudo find /path/to/your/root/directory -type f -exec chmod 644 {} \;    
********************************************************************************

SET directory permissions

********************************************************************************
sudo find /path/to/your/root/directory -type d -exec chmod 755 {} \;
********************************************************************************

I prefer to own all the directories and files (it makes working with everything much easier), so I do:

********************************************************************************
sudo chown -R www-data:www-data /path/to/your/root/directory
********************************************************************************

Then I give both myself and the webserver permissions:

********************************************************************************
sudo find /path/to/your/root/directory -type f -exec chmod 664 {} \;    
sudo find /path/to/your/root/directory -type d -exec chmod 775 {} \;
********************************************************************************

Whichever way you set it up, then you need to give read and write permissions to the webserver for storage, cache and any other directories the webserver needs to upload or write too (depending on your situation), so run the commands from bashy above :

********************************************************************************
sudo chgrp -R www-data storage bootstrap/cache
sudo chmod -R ug+rwx storage bootstrap/cache
********************************************************************************

Now, you're secure and your website works, AND you can work with the files fairly easily

Source: https://laracasts.com/discuss/channels/general-discussion/laravel-framework-file-permission-security/replies/163407



















***

**Git Notes**  

git config --list

git config --global user.name ""

git config --global user.email 


Navigate to the directory and type:
git init
git status
git add helloWorld.txt
git add .
git status
git commit -m "Commit hello world text doc"


initialize ASAP when starting project b/c that's when history starts

git status
	tells you what branch you're on (master branch)
	tells you what commit you're on (initial)
	tracked and untracked files

there are 2 steps to create a new version (commit)

must first stage your files. staging areas are not saved; it's temporary

shows previous history of all commits we made
	git log

git add <filename.ext>
git commit -m "Initial Commit - Added readme file"

add everything that's not being tracked
	git add "*.txt"
	git add .

git remote add origin https://github.com/heyjames/giting_started.git
	this is a place where we want to send our git repo.
	you can have multiple ones like staging, production, store source code like github and push to whichever one you want
	"origin" can be called "staging" or "live"

git push -u origin master
	"-u" means save this as the default