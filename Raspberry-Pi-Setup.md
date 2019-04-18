This page contains information on setting up Raspberry Pi software and connecting to the Pis.
See [[Raspberry Pi 3 Image Setup]] for instructions on creating the base image or deploying
the image to and SD card.


# Connecting to Rasberry Pis

## Login details

Username `crues`, password `dapamaka`.


## Connect to Pi via SSH

Connect to the same WiFi network as the Pi. For the ad-hoc network, use SSID="CruesNet", and use
a static IP address not used by any of the robots (such as 192.168.1.1).

[Creating an ad-hoc network on the laptop](https://help.ubuntu.com/community/WifiDocs/Adhoc)

[Tutorial used](https://www.thepolyglotdeveloper.com/2017/02/connect-raspberry-pi-pi-zero-usb-ttl-serial-cable/)

Then run in console:

`ssh -X pi@192.168.1.2` for blinky, substitute last digit with 3 for inky, 4 for clyde.

Files can be copied with:

`scp path/to/file pi@blinky:path/to/destination` 

Add `-r` to copy directories.

## Re-enable Network Manager

To re-enable the network manager, open `sudo nano /etc/NetworkManager/NetworkManager.conf` and set managed to `true`. Save and then run `sudo service network-manager restart` to re-enable the network manager. This will allow the RPi to connect to Eduroam.

## Connect to Pi with USB/TTL cable

This is a backup option for when connecting via SSH isn't possible, e.g. because the networks aren't configured correctly. Connect red, black, white, and green jumper wires to pins 2, 6, 8, and 10 respectively, then plug USB into the PC. Then run:

`sudo screen /dev/ttyUSB0 115200`

(Depending on your PC, device name may not be `ttyUSB0`, however.) If screen is not installed yet:

`sudo apt install screen`

Finally, hit enter to reach login.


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
