# Objective
In this tutorial, you can learn how to transmit data from your device to IoT backend service in secure manner but easy handling and device friendly way.

# Preparation
- RPi connected with SORACOM Air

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

## Protocol conversion
When you want to send data to some HTTP(S) endpoint but your device is not capable to handle HTTP(S), Beam can translate data from raw TCP/UDP to HTTP(S) POST as JSON. With this feature, you can develop your IoT backend service with familiar web API framework without modification of device.

As data from your device could be binary, we wrap it as base64 encoded data in JSON.
For example, if you submit `foobar`, "payload" in JSON becomes `{"payload"=>"Zm9vYmFyDQo="}`

Currently, Beam supports the following protocol conversions.

| Device Protocol | Server Protocol |
|:-----------:|:------------:|
| TCP | HTTP(S) |
| UDP | HTTP(S) |