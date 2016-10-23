# PlexServer Setup for Raspberry Pi 3 B

## Install Raspbian OS on SD Card

The output on your system will vary, but you need it only to identify your SD card. Insert the card into your card reader now, and after a few seconds, run the command again.

    df -h

In the following command, you have to replace /dev/disk3s1 with the location of your SD card:

    diskutil unmount /dev/disk3s1

This unmounts the SD card, and you can finally copy the Debian image to it. For this operation, you need the name of the SD card’s raw device. You can derive it from the SD card’s location by deleting s1 and putting an r in front of disk. So, on my system, it’s /dev/rdisk3.

If you’re absolutely sure that you’ve chosen the right target, run the following command:

    sudo dd if=2012-07-15-wheezy-raspbian.img of=/dev/rdisk3 bs=1m

Finally, you can eject the card.

    diskutil eject /dev/rdisk3

## Pi Settings

From here, boot up the Raspberry Pi, expand filesystem to fill SD card and configure the settings to your liking.

## Lock IP

Get local IP:

    hostname -I

Edit configs:

    sudo nano /boot/cmdline.txt

Add IP to end of line:

    ip=THE IP ADDRESS YOU WROTE DOWN

Reboot system:

    sudo reboot

## Setup Remote VNC

### Install x11vnc

    sudo apt-get install x11vnc

Looks like it requires you to set up a password:

    x11vnc -storepasswd

Test installation and connection

    x11vnc -forever -usepw -display :0 -ultrafilexfer

Check the service is active and listening

    $ sudo netstat -nlp | grep vnc
    tcp        0      0 0.0.0.0:5900            0.0.0.0:*               LISTEN      2575/x11vnc  

### Make x11vnc to start on boot

    # ~/.config/autostart/x11vnc.desktop
    [Desktop Entry]
    Encoding=UTF-8
    Type=Application
    Name=X11VNC
    Comment=
    Exec=x11vnc -forever -usepw -display :0 -ultrafilexfer
    StartupNotify=false
    Terminal=false
    Hidden=false

Be sure there is not problems to access to this file:

    sudo chmod a+r ~/.config/autostart/x11vnc.desktop

### Make the Raspberry to be visible in the sharing network of the Mac

    sudo apt-get install netatalk
    sudo apt-get install avahi-daemon
    sudo update-rc.d avahi-daemon defaults

Config:

    # /etc/avahi/services/afpd.service
    <?xml version="1.0" standalone='no'?><!--*-nxml-*-->
    <!DOCTYPE service-group SYSTEM "avahi-service.dtd">
    <service-group>
       <name replace-wildcards="yes">%h</name>
       <service>
          <type>_afpovertcp._tcp</type>
          <port>548</port>
       </service>
    </service-group>

Config 2:

    # /etc/avahi/services/rfb.service
    <?xml version="1.0" standalone='no'?>
    <!DOCTYPE service-group SYSTEM "avahi-service.dtd">
    <service-group>
      <name replace-wildcards="yes">%h</name>
      <service>
        <type>_rfb._tcp</type>
        <port>5900</port>
      </service>
    </service-group>

### Restart service:

    sudo /etc/init.d/avahi-daemon restart

## Install Plex Server

First we update our list of available software and then upgrade the software. We will use an operator to join two commands together. The first command updates the list of software and if that completes successfully, then the last part of the sequence, a software upgrade is started and any suggested files are auto installed.

In the terminal type.

    sudo apt-get update && sudo apt-get upgrade -y  
 
Now we are going to upgrade the distribution, Raspbian, software. To ensure that our operating system is fully up to date. In the terminal type.
 
    sudo apt-get update && sudo apt-get dist-upgrade  
 
Once completed and the terminal is returned to you enter the next command to install the HTTPS transport package to enable access to HTTPS content over the Internet.
 
    sudo apt-get install apt-transport-https -y --force-yes  
 
Next we shall download a key that will authenticate our downloads to ensure they are safe
 
    wget -O - https://dev2day.de/pms/dev2day-pms.gpg.key  | sudo apt-key add -  
 
With the key downloaded we now add a new repository to our list, this repository is provided by dev2day.de who has worked on the packages that will power our Plex install.

    echo "deb https://dev2day.de/pms/ jessie main" | sudo tee /etc/apt/sources.list.d/pms.list  
 
We now update our list again, to ensure that we now have the latest updates for the Plex Media Server.
 
    sudo apt-get update  
 
Lastly we install the Plex Media Server software.
 
    sudo apt-get install -t jessie plexmediaserver -y  
 
The install will only take a few minutes and once completed the Plex Media Server will automatically start as a background service on your Pi.

At this point it is worth rebooting your Raspberry Pi 3 as proceeding without a reboot caused a bug when trying to configure the Plex server via the browser.

To reboot in the terminal type.
 
    sudo reboot

## Mount External Hard Drive

This will now open the Plex Media Server software and we will need to read and accept the Terms and Conditions before progressing.

Once Plex has loaded take a few moments to get familiar with the interface. Specifically the libraries, which will house your media collection.

The SD card of our Raspberry Pi is rather small, so let's add an external hard drive and store our media there.
Plug in your USB drive. Nothing will happen in Plex until we mount the drive. In Linux, mounting a drive means that it is ready to be used. On your Raspberry Pi, in the terminal type
 
    dmesg  
 
You will see a lot of text whizz up the screen but keep a look out for your hard drive.

So now lets create somewhere to link our hard drive to the Raspberry Pi this will be a directory called “library”. In the terminal type
 
    sudo mkdir /mnt/library  
 
Find drive address.

    df -h
 
Edit mount config

    sudo nano /etc/fstab  
 
So now we shall mount our drive, got to the last line which starts with a “/” and make a new line under it. Enter the following and try and keep your spacing similar to those above.
 
    /dev/sda1    /mnt/library   vfat   defaults    0    0  
 
To save your work press CTRL + O followed by Enter. Then to exit press CTRL + X.

Reboot your Raspberry Pi.
 
    sudo reboot  
 
Once the Pi has booted back up navigate to your content by typing.
 
    cd /mnt/library  
 
Now we need to see where our content is, so to find it type
 
    ls  
 
You should see lots of directories and files, just as you arranged them on your main computer.

Our next step involves enabling access to the files for any user. As our server will be in our home we shall enable access to all of the content for all of the users. Typically this is not the done thing for big servers in production but for our server this is fine. So to enable access we need to type
 
    sudo chmod 777 -R /mnt/library  

## Optional: Install Handbrake

A recent (stable) HandBrake version for ARMv7 with NEON support. It's a great video converter and ripper. On the RPi3 it can convert a SD video faster than real time (ca. 28 FPS).

To install it:

    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install gdebi-core
    wget http://steinerdatenbank.de/software/ghb_0.10.5-1_armhf.deb
    sudo gdebi ghb_0.10.5-1_armhf.deb

## Make HFS+ HD read/write

Install hfs+ utils for Ubuntu

    sudo apt-get install hfsplus hfsutils hfsprogs

Connect HD to Mac and disable journaling:

    sudo diskutil disableJournal volumeName

Reboot Pi with HD attached and run

    sudo fsck.hfsplus /dev/sda2

And reboot the system

    sudo reboot

## Increase Swap size

We will change the configuration in the file */etc/dphys-swapfile *:

    sudo nano /etc/dphys-swapfile

The default value in Raspbian is:

    CONF_SWAPSIZE=100

We will need to change this to:

    CONF_SWAPSIZE=1024

Then you will need to stop and start the service that manages the swapfile own Rasbian:

    sudo /etc/init.d/dphys-swapfile stop
    sudo /etc/init.d/dphys-swapfile start

You can then verify the amount of memory + swap by issuing the following command:

    free -m

The output should look like:

    total     used     free   shared  buffers   cached
    Mem:           435       56      379        0        3       16
    -/+ buffers/cache:       35      399
    Swap:         1023        0     1023