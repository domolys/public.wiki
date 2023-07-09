# Image
http://debian.mirror.iweb.ca/debian-cd/12.0.0-live/amd64/iso-hybrid  
- **debian-live-12.0.0-amd64-standard.iso**

Download from debian.mirror.iweb.ca: [debian-live-12.0.0-amd64-standard.iso](http://debian.mirror.iweb.ca/debian-cd/12.0.0-live/amd64/iso-hybrid/debian-live-12.0.0-amd64-standard.iso)

# Repos
- **main contrib non-free**
  
Sources for Bookworm (released as Debian 12.0 (stable) on 10th June 2023)  

    sudo nano /etc/apt/sources.list

>deb http://deb.debian.org/debian bookworm main contrib non-free  
>deb http://deb.debian.org/debian-security/ bookworm-security main contrib non-free  
>deb http://deb.debian.org/debian bookworm-updates main contrib non-free  

    sudo apt update
    sudo dpkg --configure -a
    sudo apt upgrade
    sudo apt install locales