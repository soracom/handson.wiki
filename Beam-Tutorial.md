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

# How to use Beam (HTTP to HTTPS)
To use Beam, you need to specify a group to a SIM, then put configuration into the group.

In this section, we will create a group with HTTP to HTTPS setting.

## Create a Group 
First of all, you need to create a group if you did not create one already. 

Open "Menu" in top/left corner, and select "Groups". In the "Groups" screen, you can create a group by clicking on "+ Add" button. You are asked to give it a name, which can be anything you want (like "Handson" or something).

![](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_handson_beam_001.PNG)

## Configure Group
Click on the group name in the list to open group detail. You may see several service names.

Click on "SORACOM Beam" to open the Beam configuration section. 

Click on "+" button to show entry point list, then choose HTTP entry point.

"SORACOM Beam - HTTP configuration" dialog comes up and you need to fill information.

- Configuration name : this can be anything but let's input "HTTP to HTTPS"

- Entry point -> Path : specify "/"

- Destination -> Host name : specify "beamtest.soracom.io" (this is our test server for Beam)
- Destination -> Port number : keep it blank or specify "443" (You can skip "Port number" if you use default port for HTTPS, which is 443/tcp)
- Destination -> Path : specify "/"

It should be like this.

![](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_handson_beam_002.PNG)

Scroll down to the bottom and click on "Save".

## Change group of your SIM
Go back to "SIM Management" from upper/left corner "Menu", then choose the SIM RPi is using and from "Actions" menu, click on "Change group".

You are asked which group to associate, click on ▼ to show dropdown list and choose the group you created.

![](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_harvest_005.PNG)


Lastly, click "Update" to apply.

## Test from RPi
Now You are all set. Login to the RPi and type following command.

### Command
```
curl https://beamtest.soracom.io
curl http://beam.soracom.io:8888
```

### Result
```
pi@raspberrypi:~ $ curl https://beamtest.soracom.io
Hello Unknown Client...

== HTTP Headers ==


pi@raspberrypi:~ $ curl http://beam.soracom.io:8888
Hello Unknown Client...

== HTTP Headers ==

```

You can see the same result as HTTPS request when accessing beam via HTTP protocol. So, if the device is not capable to access HTTPS server, beam can proxy it as a SSL accelerator.

## Use SIM authentication info
Your RPi connected to SORACOM Air is already authenticated by SORACOM. SORACOM can add some information of your SIM card upon accessing target server. 

![](https://soracom-files.s3.amazonaws.com/handson/beam_http2https_01.png)

Go back to "Group" setting by clicking on group name of SIM, then open SORACOM Beam and click "..." button on the right.

You can see "Header manipulations" in the bottom. Turn on "IMSI header", "IMEI header", "Signature header", then press [+] button next to "Pre-Shared Key".

"Credentials set ID" and "Description" can be anything. Type in "topsecret" in "Pre-Shared Key".

> "topsecret" is the password we already set in Beam test server.


![](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_handson_beam_003.PNG)


Then, click "Register" to get back to "HTTP configuration", click on "Save" to apply setting.

Execute following command on RPi.

### Command
```
curl http://beam.soracom.io:8888
```

### Result
```
pi@raspberrypi:~ $ curl http://beam.soracom.io:8888
Hello SORACOM Beam Client 89423xxxxxxxxxx !

== HTTP Headers ==
HTTP_X_SORACOM_IMEI = 35636xxxxxxxxxx
HTTP_X_SORACOM_IMSI = 89423xxxxxxxxxx
HTTP_X_SORACOM_SIGNATURE = ccafbf350fffd01f5f4fd0dac0b34da80870864b54c621c97c1125ba30f1e4a7
HTTP_X_SORACOM_SIGNATURE_VERSION = 20151001
HTTP_X_SORACOM_TIMESTAMP = 1494662049112

= Signature Verification =
Pre shared key = topsecret

stringToSign:
x-soracom-imei=35636xxxxxxxxxxx-soracom-imsi=89423xxxxxxxxxxx-soracom-timestamp=1494662049112

calculated_signature:
SHA256('topsecret'+stringToSign) = ccafbf350fffd01f5f4fd0dac0b34da80870864b54c621c97c1125ba30f1e4a7

provided_signature:
ccafbf350fffd01f5f4fd0dac0b34da80870864b54c621c97c1125ba30f1e4a7

signature:
Match!
```

Output may have changed. Beam test server knows this request is from the SIM card with IMSI(89423xxxxxxxxxx).
Server can know this information by checking HTTP_X_SORACOM_IMSI header.

To prevent fraud access, you can check signature. The server can calculate it from "Pre-Shared Key" and IMSI and IMEI and timestamp. If the signature matches, you can prove this access is actually from the SIM card.

# Using protocol conversion (TCP to HTTPS)
![](https://soracom-files.s3.amazonaws.com/handson/beam_tcp2https_00.png)

If your device is not capable to handle HTTP(S) but still want to send data safely and process on a HTTP(S) based system, Beam will proxy the data.

Let's try TCP to HTTPS conversion.

## Add Configuration
- Open "Groups" and click on the group name.

Click on "SORACOM Beam" to open the Beam configuration section. 

Click on "+" button to show entry point list, then choose "TCP to HTTP/HTTPS" entry point.

"SORACOM Beam - TCP to HTTP/HTTPS configuration" dialog comes up and you need to fill information.

- Configuration name : this can be anything but let's input "TCP to HTTPS"

- Destination -> Host name : specify "beamtest.soracom.io" (this is our test server for Beam)
- Destination -> Port number : keep it blank or specify "443" (You can skip "Port number" if you use default port for HTTPS, which is 443/tcp)
- Destination -> Path : specify "/"

- Header manipulations -> IMSI header/IMEI header/Signature header : all ON
- Header manipulations -> Pre-Shared Key : choose the same key you created in HTTP to HTTPS part.

It should be like this.

![](![](https://soracom-files.s3.amazonaws.com/handson/beam_tcp2https_02.png))


![](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_handson_beam_004.PNG)



## Test from RPi
You can use nc(netcat) program to send data in raw TCP socket. Specify beam endpoint and port to connect.

### Command
```
nc beam.soracom.io 23080
foobar (or anything you want to submit)
(Ctrl+C to exit) 
```

### Result
```
pi@raspberrypi:~ $ nc beam.soracom.io 23080
foobar
200 Access Authorized: {"payload"=>"Zm9vYmFyCg=="} => foobar


```

The server authenticated your SIM by checking signature, and received your data in base64 encoded format, and decoded content matches the original data you sent.

# Clean-up
Since Beam configuration itself will not cause any charge, you can keep them as is for free. But if you still want to remove resources, you can delete entry point configuration or group itself.
