This page contains information on setting up Raspberry Pi software and connecting to the Pis.


# Connecting to Rasberry Pis

## Login details

Username `pi`, password `dapamaka`.


## Connect to Pi via SSH

Connect to the same WiFi network as the Pi. For the ad-hoc network, use SSID="MYNETWORK".

[Creating an ad-hoc network on the laptop](https://help.ubuntu.com/community/WifiDocs/Adhoc)

[Tutorial used](https://www.thepolyglotdeveloper.com/2017/02/connect-raspberry-pi-pi-zero-usb-ttl-serial-cable/)

Then run in console:

`ssh pi@192.168.1.3` for blinky, substitute last digit with 2 for inky, 4 for clyde. (1 for andrew's laptop on WANET, 5 for David's laptop on WANET).

Files can be copied with:

`scp path/to/file pi@blinky:path/to/destination` 

Add `-r` to copy directories.


## Connect using WiFi hotspot

RPis are configured to automatically connect to WiFi network named `CruesNet` with password `dapamaka`, so if there's a problem with the WANET, you can create a hotspot with those details. Then SSH as usual. (Check hotspot for the allocated IP address.)

## Re-enable Network Manager

To re-enable the network manager, open <code>sudo nano /etc/NetworkManager/NetworkManager.conf</code> and change the managed line to true. Save and then run <code>sudo service network-manager restart</code> to re-enable the network manager.

## Connect to Pi with USB/TTL cable

This is a backup option for when connecting via SSH isn't possible, e.g. because the networks aren't configured correctly. Connect red, black, white, and green jumper wires to pins 2, 6, 8, and 10 respectively, then plug USB into the PC. Then run:

`sudo screen /dev/ttyUSB0 115200`

(Depending on your PC, device name may not be `ttyUSB0`, however.) If screen is not installed yet:

`sudo apt install screen`

Finally, hit enter to reach login.


# OS

RPis are running on Raspbian Stretch Lite. A disk image with Raspbian and ROS preinstalled is available and can be flashed onto an SD card using the following command:

`dd if=path/to/image.img of=/dev/SDCARD bs=4M status=progress`

Replace `SDCARD` by the device name, which can be found by comparing the contents of `/dev/` before and after inserting the card. May require `sudo`. `bs=4M` sets the block size, which should speed up the process, but the command will still take around 10 minutes to run. CAREFUL with these commands, as `dd` can easily overwrite your hard drive if you enter the wrong paths.

To create a backup image of an SD card: 

`dd if=/dev/SDCARD of=path/to/image.img bs=4M status=progress`


# Hostnames

Each robot should have a unique hostname for identification over the network. The hostname can be set by editing the following files:

`/etc/hostname`

`/etc/hosts`

More details [here](https://thepihut.com/blogs/raspberry-pi-tutorials/19668676-renaming-your-raspberry-pi-the-hostname).

Hostnames are currently `blinky` (red), `inky` (blue), and `clyde` (yellow).


# Command line tools

Overview of some useful Unix command line tools.

## Tmux

Tmux is the terminal multiplexer, which allows using multiple terminals within a single console window. To enter a Tmux session, run `tmux`. Navigating around Tmux is done using `Ctrl b` followed by another keystroke. Useful keyboard shortcuts:

* To split a pane horizontally: `Ctrl b` `%`
* To split a pane vertically: `Ctrl b` `"`
* To switch between open panes: `Ctrl b` followed by an arrow key
* To exit (detach) Tmux: `Ctrl b` `d`

[Cheat sheet](https://gist.github.com/MohamedAlaa/2961058) with more keyboard shortcuts.
