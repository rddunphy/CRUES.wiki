Instructions for creating and setting up the Lubuntu/ROS image for the Raspberry Pi 3 model B+.


# Deploying an image

If the `blinky` image is available, it can be deployed to an SD card by running `sudo dd if=path/to/blinky.img of=/dev/SDCARD bs=4M status=progress`. Careful with this command, as `dd` can overwrite your hard drive if the wrong file paths are specified. Change `SDCARD` to the name of the SD card drive, which can be found by running `lsblk`.

(If the image is compressed, run `ungz blinky.img.gz` first.)

The existing image is for a 32GB SD card.

Change the hostname to the name of the robot in `/etc/hostname` and `/etc/hosts`.

Change the IP address to the address corresponding to the hostname in `/etc/network/interfaces`. (See table in [[Inter‐robot Communication]].)


# Creating the image

This section describes how the `blinky` image was created, which may need to be repeated if a working image is not available.


## Source image

The base image is a Lubuntu installation from Ubiquity Robots ([download here](https://downloads.ubiquityrobotics.com/pi.html)), which has ROS Kinetic preinstalled. The image used is `2019-02-10-ubiquity-xenial-lxde.img`. Download the source image, then copy it to the SD card using `sudo dd if=path/to/2019-02-10-ubiquity-xenial-lxde.img of=/dev/SDCARD bs=4M status=progress`. The image will resize to fill the SD card on the first boot.


## CRUES configuration

### Disable startup scripts

Run `sudo systemctl disable magni-base` to disable Ubiquity startup scripts.

Disable the desktop environment by running `sudo systemctl disable lightdm.service`. This will make the Pi boot to a console instead of the LXDE desktop environment. To start the desktop environment at a later time, run `systemctl start lightdm.service`.

### Change user name

Rename the main user from `ubuntu` to `crues` by creating a temporary user, logging on as that user, running:

```
sudo killall -u ubuntu
sudo usermod -l  crues ubuntu
sudo groupmod -n crues ubuntu
sudo usermod -d /home/crues -m  crues
sudo usermod -c "CRUES" crues
```

Then delete the temporary user. Finally, change all references to `/home/ubuntu/` to `/home/crues/` (e.g. using `rpl`), including in `~/.bashrc`.

Change password for `crues` to `dapamaka` by running `passwd`. (Default password is `ubuntu`.)

### Hostname and network configuration

Set hostname to e.g. `blinky` by replacing references to the hostname in `/etc/hostname` and `/etc/hosts`.

To configure the ad-hoc WiFi network, add the following to the end of `/etc/network/interfaces`:

```
auto wlan0
iface wlan0 inet static
    address 192.168.1.2
    netmask 255.255.255.0
    wireless-channel 1
    wireless-essid CruesNet
    wireless-mode ad-hoc
```

### Software installation and update

Deploy the CRUES packages to the RPi using the `crues_deploy` script.

Execute the `install.sh` script in the RPis home directory in order to install dependencies from Apt and Pip.

Finally, update all installed software with: 

```
sudo apt update
sudo apt upgrade
```

## Back up image

Run `sudo dd if=/dev/SDCARD of=path/to/blinky.img bs=4M status=progress` to create a backup of the image, which can be deployed to other robots.