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
The sensor has 4 pins. Connect those to RPi in following order.

**Please connect Power(red) cable at the end**

1. GND (0V Ground)
Connect to RPi Ground

2. TRIG (Trigger Pulse Input)
Connect to RPi GPIO2 with blue cable

3. ECHO (Echo Pulse Output)
Connect to RPi GPIO3 with yellow cable

4. VCC (5V Power Input)
Connect to RPi 5V Power with red cable.

![Sensor](https://soracom-files.s3.amazonaws.com/handson/ultrasonic_wiring_sensor.jpg)

![RPi](https://soracom-files.s3.amazonaws.com/handson/ultrasonic_wiring_rpi.jpg)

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


# Appendix
1. Raspberry Pi GPIO pin layout

![GPIO pinout](https://upload.wikimedia.org/wikipedia/commons/6/61/Raspberry-pi-gpio.png)