# Introduction
In this workshop, you will be connecting from your WiFi-enabled laptop/tablet to Raspberry Pi using SSH.
To do this, first, your Raspberry Pi needs to be powered-on and your laptop will need to be connected to the same WiFi network sub-net.
 - WiFi: SSID “soracom-event-10” / WPA2 “soracom7” or 
 - WiFi: SSID “soracom-event-20” / WPA2 “soracom7” depending on your device

<img src="https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/workshop_wiki_img2_005.png"  width="80%">


# Step 1: Install SSH client

For Mac/Linux users, the SSH client is built in: pull up a Terminal window from Launchpad by typing “Terminal” into the Search box at the Top-Center of the Launchpad screen.
For Windows, please install an SSH client. Here, we’ll use the example of “PuTTY” (http://www.putty.org/) but there are others - if you have one installed, feel free to use it.


# Step 2: Connecting to Raspberry Pi

For this workshop, all RPi devices are already connected to the WiFi network with an assigned IP address (label stuck to the plastic casing). As long as you are in the same WiFi network (provided WiFi SSID), you should be able to connect to your assigned Raspberry Pi using the IP address printed on the device.

<img src="https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/workshop_wiki_img2_004.png"  width="80%">


Using a terminal window you would specify ssh pi@192.168.xxx.xxx as your command.
The credentials for your Raspberry Pi are UID “**pi**” / PWD “**raspberry**” - when the command-line asks for your password, type it in, all lower-case (please check spelling, “rasberry” is incorrect).

# Optional Step

Once you're connected, please run the following cleanup script on RPi (copy after $ and paste to your terminal):

## Command
```
sudo rm /etc/NetworkManager/dispatcher.d/90.set_ppp_route_metric; sudo nmcli connection delete soracom; sudo apt-get remove --purge network-manager; sudo apt-get remove --purge python-requests; sudo rm -rf /home/pi/*
```

Tips: This step is for cleaning up the RPi from the previous workshop. In case, the previous person did not run the cleanup script at the end.