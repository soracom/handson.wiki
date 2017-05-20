# Introduction
You can learn how to control your device remotely and safely by using SORACOM Beam and MQTT.

# Preparation
- RPi connected with SORACOM Air
- Solderless Breadboard
- LED
- Resistor
- 2 x Jumper wires

# What is MQTT
## Basics
## Install and test client (MQTT.fx) on PC

# What is SORACOM Beam
SORACOM Beam (“Beam”) is a service that enables you to offload the high-load processes resulting from device encryptions into the cloud and to set up their destination. By using Beam, you can easily manage your IoT devices anytime and anywhere through the cloud. You do not need to directly set up large numbers of devices.

# Beam Features
## Secure uploads and downloads using encryption
Sending and receiving sensitive information through IoT devices need to go through an encryption process, but sometimes it is difficult to do so with the limited resources on IoT devices. In these situations, the encryption can be done using SORACOM resources.
By using Beam, it will do what your device has difficulty doing, i.e., encrypt communication between your devices and your server for you.

With Beam, when uploading data from your IoT device, the data will be sent to the end point in Beam through a closed 3G/LTE network.　The data emerging from Beam will be encrypted so that you can deliver it to your server safely and securely.

![](https://soracom.io/img/fig_beam_01_en.png)

More specifically, TLS (Transport Layer Security) is used between Beam and your server, and the data is encrypted during both data upload and data download (data communication between Beam endpoint and your server).
Through TLS, besides encryption of information, peer connection (to check whether your server has been spoofed by a malicious third party) and detection of information tampering (to check whether the data has been rewritten intentionally by a malicious third party) are also possible.

In this way, you can encrypt any data communication of IoT devices that do not support data encryption due to CPU and power limits. Complicated processes like certificate management and responses to vulnerabilities can be offloaded to the cloud and the encrypted data can be easily used.

Currently, Beam supports the following encryption offloading.

| Device Protocol | Server Protocol |
|:-----------:|:------------:|
| HTTP | HTTPS |
| MQTT | MQTTS |
| TCP | TCPS |

In this tutorial, we will use MQTT to MQTTS offloading.

# Connect RPi to MQTT using Beam
> publish / subscriber via Beam
## Configure Beam setting for MQTT
## install mosquitto-clients
## use mosquitto_pub/sub commands

# Test LED with RPi
Now, let's test LED with RPi.

## Turn LED on (using 3.3v and GND pin)
## Turn LED on/off (using GPIO command?)
## Blink LED using (using Python code)

# Controlling LED via Beam MQTT
## Install node.js and MQTT test app
```
curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -
sudo apt install nodejs

mkdir beam_mqtt
cd beam_mqtt
curl -O https://soracom-files.s3.amazonaws.com/handson/beam_mqtt/app.js
curl -O https://soracom-files.s3.amazonaws.com/handson/beam_mqtt/packages.json
npm i
```
## Start the app to control LED
`node app.js`

## On you computer, you can now remotely control your LED
## Turn LED on
`mosquitto_pub -h beamtest.soracom.io -p 1883 -t 'imsi_in/295057330042739'  -m "on" -u beamuser -P passwd`
## Turn LED off
`mosquitto_pub -h beamtest.soracom.io -p 1883 -t 'imsi_in/295057330042739'  -m "off" -u beamuser -P passwd`
## Blink LED using
`mosquitto_pub -h beamtest.soracom.io -p 1883 -t 'imsi_in/295057330042739'  -m "blink" -u beamuser -P passwd`


# Cleanup