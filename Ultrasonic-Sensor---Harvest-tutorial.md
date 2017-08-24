# Preparation
- RPi connected with SORACOM Air
- Ultrasonic Sensor HC-SR04
- Solderless Breadboards
- 4 x Jumper wires

# How Ultrasonic Sensor works

Quote from [User's Manual](https://docs.google.com/document/d/1Y-yZnNhMYy7rwhAgyL_pfa39RsB-x2qR4vP8saG73rE/edit)

> The HC-SR04 ultrasonic sensor uses sonar to determine distance to an object like bats or dolphins do. It offers excellent non-contact range detection with high accuracy and stable readings in an easy-to-use package. From 2cm to 400 cm or 1” to 13 feet. It operation is not affected by sunlight or black material like Sharp rangefinders are (although acoustically soft materials like cloth can be difficult to detect). It comes complete with ultrasonic transmitter and receiver module.

To measure distance, follow these steps.

1. Send a pulse of HIGH (5V) to "Trig" pin at least 10 us (=0.00001 seconds).
2. Start measuring time when "Echo" pin becomes HIGH (5V). (=when ultrasonic waves sent)
3. Stop measuring time when "Echo" pin becomes LOW(0V). (=when reflected waves received)

If the measured time was t (sec), distance to object can be obtained by following formula.

`distance(m) = 340(m/sec) x t (sec) / 2 (because of round trip)`

> speed of sound depends on temperature, but roughly around 340 m/sec in the normal air.

# How to connect
### Please connect Power(red) cable at the end
### If the sensor gets hot or it smells burnt, unplug all connectors from RPi

The sensor has 4 pins. Connect those to RPi in following order.
(See the picture image and the diagram if not clear)

1. GND (0V Ground)
Connect to RPi Ground

2. TRIG (Trigger Pulse Input)
Connect to RPi GPIO2 with blue cable

3. ECHO (Echo Pulse Output)
Connect to RPi GPIO3 with yellow cable

4. VCC (5V Power Input)
Connect to RPi 5V Power with red cable.

### Picture Image of RPi 3 Model B 

![Sensor](https://soracom-files.s3.amazonaws.com/handson/ultrasonic_wiring_sensor.jpg)

![RPi](https://soracom-files.s3.amazonaws.com/handson/ultrasonic_wiring_rpi.jpg)
### Caution: There is 1 pin open on the left (no pin for 3v and 5v power)

### Picture Image of RPi Zero W

![RPi Zero](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_handson_img_sensor001.jpg)


### Diagram

![Wiring](https://soracom-files.s3.amazonaws.com/handson/ultrasonic_wiring.png)

### RPi GPIO pin layout can be found in [appendix](#appendix)


# Test sensor
We have a [script](https://soracom-files.s3.amazonaws.com/handson/hcsr04.py) written in Python.
To download and test it on RPi, enter following command in the terminal.

## Command
```
curl -O https://soracom-files.s3.amazonaws.com/handson/hcsr04.py
python hcsr04.py
```

## Result
```
pi@raspberrypi:~ $ curl -O https://soracom-files.s3.amazonaws.com/handson/hcsr04.py
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  1752  100  1752    0     0   2650      0 --:--:-- --:--:-- --:--:--  2650
pi@raspberrypi:~ $ python hcsr04.py
distance: 46.0 cm
distance: 46.4 cm
distance: 46.0 cm
distance: 47.2 cm
     :
     : (Hit Ctrl+C to stop)
```

## Troubleshoot
### If you see following error, download did not succeed. Please re-download the script by curl command again.

#### pattern 1
```
pi@raspberrypi:~ $ python hcsr04.py
python: can't open file 'hcsr04.py': [Errno 2] No such file or directory
```

#### pattern 2
```
pi@raspberrypi:~ $ python hcsr04.py
  File "hcsr04.py", line 1
    <?xml version="1.0" encoding="UTF-8"?>
    ^
SyntaxError: invalid syntax
```

#### Please try to copy and paste from the document than to type what you see in your eyes.

### If it does not display anything, please stop(Ctrl+C) and make sure your wiring is correct.
```
pi@raspberrypi:~ $ python hcsr04.py
(nothing)
```

# Visualize sensor data with SORACOM Harvest
## What is SORACOM Harvest
SORACOM Harvest (Harvest) is a service to collect and accumulate data from IoT devices.
By using mobile communication provided by SORACOM Air, sensor data, position information, etc. can be easily accumulated on the "SORACOM" platform on the cloud without troubles through mobile communication.

### Features of Harvest
#### Easy data collection and accumulation

By using Harvest, customers can easily realize a series of flows from sending, storing, and visualizing data without having to separately prepare a server or storage if there is an IoT device and SORACOM Air. It realizes visualization of data of IoT device even if the application is not ready.

![](https://soracom.io/img/fig_harvest01.png)

The protocol supports HTTP, TCP, UDP.
Devices can input data to the cloud service with just these simple implementations.

Data will be stored for 40 days. If you want to do more full-scale data collection and analysis, you can transfer data to other clouds and storage at arbitrary timing and build your own data analysis infrastructure yourself.

#### Data visualizatio!

The accumulated data can be checked from the user console, graph and transmitted message.

![](https://soracom.io/img/fig_harvest02.png)

For further information, please refer to [developers site](https://dev.soracom.io/en/start/harvest/)

# Enable Harvest
To use Harvest, you need to enable Harvest in the Basic settings of Group by following steps.

1. Open existing or create a new SIM group
- From the "Menu" of upper/left corner in SORACOM User Console, choose "Groups".
![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_harvest_001.PNG)

- Click on the group you want to configure, or push "+ Add" button to create a new group then click on it.
![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_harvest_002.PNG)

2. Enable Harvest
- Click on "SORACOM Harvest" to open setting and change toggle switch to "ON", then press "Save".
![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_harvest_003.PNG)
- Press "OK to confirmation dialog.

3. Attach the group to SIM
- Go back to SIM Management menu from the upper/left "Menu".
![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_harvest_004.PNG)
- Click on SIM to mark checkbox, choose "Change group" from "Actions" dropdown menu.
![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_harvest_005.PNG)

# Send test data to Harvest

It is very easy to send data to Harvest. Let's try with curl command first.

## Command
```
curl -v -d "Hello Harvest!" harvest.soracom.io
```

## Result
```
pi@raspberrypi:~ $ curl -v -d "Hello Harvest!" harvest.soracom.io
* Rebuilt URL to: harvest.soracom.io/
* Hostname was NOT found in DNS cache
*   Trying 100.127.111.111...
* Connected to harvest.soracom.io (100.127.111.111) port 80 (#0)
> POST / HTTP/1.1
> User-Agent: curl/7.38.0
> Host: harvest.soracom.io
> Accept: */*
> Content-Length: 14
> Content-Type: application/x-www-form-urlencoded
>
* upload completely sent off: 14 out of 14 bytes
< HTTP/1.1 201 Created
< Date: Tue, 09 May 2017 15:55:55 GMT
* Server nginx/1.6.2 is not blacklisted
< Server: nginx/1.6.2
< Content-Length: 0
< Connection: Close
<
* Closing connection 0
```

## Check data on User Console
- Click on SIM in SIM Management
- Choose "Harvest data" from "Actions" dropdown menu
- It will display stored data in the bottom, you will find an entry with "Hello Harvest!" as Content.

![](http://soracom-files.s3.amazonaws.com/handson/ultrasonic_harvest2.png)

### Notice: You need to scroll down to the bottom to check this message

# Send sensor data to Harvest
Now, it is time to send more interesting data. Download another python script and run it.
> You need to install python-requests package

## Command
```
sudo apt-get install -y python-requests
curl -O http://soracom-files.s3.amazonaws.com/handson/ultrasonic_harvest.py
python ultrasonic_harvest.py
```

## Result
```
pi@raspberrypi:~ $ sudo apt-get install -y python-requests
 :
 :
pi@raspberrypi:~ $ curl -O http://soracom-files.s3.amazonaws.com/handson/ultrasonic_harvest.py
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  1169  100  1169    0     0   3636      0 --:--:-- --:--:-- --:--:--  3641
pi@raspberrypi:~ $ python ultrasonic_harvest.py
- reading distance
distance: 4.6 cm
- sending data to Harvest
<Response [201]>

- reading distance
distance: 4.7 cm
- sending data to Harvest
<Response [201]>
 :
 :
```

### Check live data update on User Console
You can enable Auto refresh feature by click on toggle switch. Then, place your hand in front of the sensor, change position to see if distance changes in the graph.

![](http://soracom-files.s3.amazonaws.com/handson/ultrasonic_harvest3.png)

# Cleanup!
As noted when enabling Harvest, your SIM card is charged for Harvest. To avoid unexpected charges*, Please turn off the Harvest from the group setting, or you can change SIM group assigned to the SIM.

![](http://soracom-files.s3.amazonaws.com/handson/ultrasonic_harvest4.png)

### *SORACOM Harvest Pricing 
> Write request: Up to 2000 requests per day, 0.05 USD per day per SIM
> If it exceeds 2000 times in one day, 0.00004 USD per request

----

# Appendix
1. Raspberry Pi GPIO pin layout

![GPIO pinout](https://upload.wikimedia.org/wikipedia/commons/6/61/Raspberry-pi-gpio.png)