# PlexServer Setup for Raspberry Pi 3 B
## Setup Headless VNC

### Lock IP
Get local IP:

    hostname -I

Edit configs:

    sudo nano /boot/cmdline.txt

Add IP to end of line:

    ip=THE IP ADDRESS YOU WROTE DOWN

Reboot system:

    sudo reboot