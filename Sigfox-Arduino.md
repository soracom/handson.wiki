# Introduction
You will how to program an Arduino board to read sensor data, send and visualise it using Sigfox network and Soracom Harvest.


# Preparation
- Arduino Micro
- Solder-less Breadboard
- DHT11 Temperature and Humidity Sensor
- Wisol Sigfox Module Breakout
- 9 x Jumper wires


- Picture image

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_device_001.png)


# Step 1: Download and install Arduino IDE

You can download it here [Arduino IDE](https://www.arduino.cc/en/main/software)


- Download Page
![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_arduino_001.jpg)


# Step 2: Wire your Arduino, Sensor and Wisol Sigfox module.
You will now wire your Arduino Micro together with DHT11 sensor and Wisol Sigfox module.  
Please be especially careful with the placement of red and black wires as a mistake could break the electronics.  

You can wire everything as follow:  
![Arduino_Wisol_DHT11_Breadboard](_imgs_sigfox/Adruino_Micro_SeaSlugLabs_Sigfox_DHT11_bb.png)

- Picture image [Top]

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_001.jpg)

- Picture image [Right]

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_002.jpg)

- Picture image [Left]

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_003.jpg)

# Step 3: Find your device PAC code and register it with Soracom
Now that your Arduino, Sensor and Module are all wired, you can connect it to your computer via USB.  
We will now open Arduino IDE and program the Arduino Micro in order to read your Sigfox module ID and PAC  
  
Upload the following code on your Arduino Micro:  
```
/*
 * Soracom Sigfox Workshop
 * Read DHT11 Sensor Data and send it to Sigfox Network
 */

void setup() {
  // Init debug Serial port
  Serial.begin(115200);
  while (!Serial) {};

  // Init Sigfox Modem Serial port
  Serial1.begin(9600);

  // Print Module ID and PAC
  Serial.println("Your Wisol module ID and PAC");
  Serial.print("ID: ");
  ATgetid();
  ReadWisol();
  Serial.print("PAC: ");
  ATgetpac();
  ReadWisol();
  Serial.println("");

  Serial.println("");
}

// the loop function runs over and over again forever
void loop() { 
	// Wait forever 
	while(true);
}

//Get data from Wisol Module
String ReadWisol(){
   delay(200);
   if (Serial1.available()>0){
      while(Serial1.available()>0){
        //We read from the sigfox module and put what it was read on the pc serial port
        Serial.write(Serial1.read());
      }
    }
}

void ATgetid(){
  delay(5);
  Serial1.println("AT$I=10");// Command to get ID
  delay(100);
}

void ATgetpac(){
  delay(5);
  Serial1.println("AT$I=11");// Command to get PAC
  delay(100);
}
```


## How to verify and uploading code to Arduino
Before run 'verify' and 'upload' the code, make sure the right 'board' is selected.

- Go to 'Tools' in the menu, 'Get board info' and select 'Arduino/Genuino Micro'.

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_sketch_001.png)

- Go to 'Tools' in the menu, 'Port' and select 'COMxx (Arduino/Genuino Micro)'.

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_sketch_002.png)

- Run 'verify' and then 'upload'. Open 'Serial Monitor' to view the output.

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_sketch_003.png)



# Step 4: Register your module on Soracom console
Go to the Soracom console, click on the menu, open up Sigfox page.  
Register your module using your ID and PAC.  
  
- From the "Menu" of upper/left corner in SORACOM User Console, choose "Sigfox Device".  

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_regist001.png)

- Click on the group you want to configure, or push "+ Add" button to create a new group then click on it.  

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_regist004.png)

# Step 5: Create a devices group and activate Harvest service
In Soracom console, click on the menu, open up Sigfox Group page.  
Create a group and in that group, activate Harvest  


## Enable Harvest
To use Harvest, you need to enable Harvest in the Basic settings of Group by following steps.

1. Open existing or create a new Sigfox Device group
- From the "Menu" of upper/left corner in SORACOM User Console, choose "Sigfox Device Groups".

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_harvest001.png)


- Click on the group you want to configure, or push "+ Add" button to create a new group then click on it.

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_harvest002.png)


2. Enable Harvest
- Click on "SORACOM Harvest" to open setting and change toggle switch to "ON", then press "Save".

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_harvest003.png)

- Press "OK to confirmation dialog.

3. Attach the group to Sigfox device
- Go back to Sigfox devices from the upper/left "Menu".

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_harvest004.png)

- Click on SIM to mark checkbox, choose "Change group" from "Actions" dropdown menu.

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_harvest005_group.png)



# Step 6: Install additional library
We will use the Adafruit DHT and Adafruit Unified Sensor libraries which you can install as follow  

- In Arduino IDE Click on Sketch > Include Library > Manage Libraries  

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_sketch_004.png)

- There you can search for 'DHT' and should the 'Adafruit DHT library'. Click on it and install it  

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_sketch_005.png)

- also, search for 'Adafruit Unified Sensor' and should the 'Adafruit Unified Sensor Library'. Click on it and install it  
  
![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_sketch_006.png)


# Step 7: Re-program your Arduino Micro to read and transmit sensor data
Now that your device has been registered, it can transmit data.  

Re-program your device with the following code:  

```
/*
 * Soracom Sigfox Workshop
 * 
 * Requirements:
 *  https://github.com/adafruit/DHT-sensor-library
 *  https://github.com/adafruit/Adafruit_Sensor
 *  
 *  
 */
#include <DHT.h>

#define DHTPIN            12         // Pin which is connected to the DHT sensor.

// Uncomment the type of sensor in use:
#define DHTTYPE           DHT11     // DHT 11 
//#define DHTTYPE           DHT22     // DHT 22 (AM2302)
//#define DHTTYPE           DHT21     // DHT 21 (AM2301)

//Set to 1 if you would like temperature in Fahrenheit
#define FAHRENHEIT 0

DHT dht(DHTPIN, DHTTYPE);
int i;
int ic;

void setup() {
  // Init debug Serial port
  Serial.begin(115200);

  // Wait for 12 min to see if Serial is connected, otherwise run the standard Sigfox-Soracom Sensor code
  for(i=0; i<720; i++){
    for(ic=0; ic<40; ic++){
      digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
      delay(50);                       // wait for a second
      digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
      delay(50);
    }
    if(Serial) break;
  }

  // Init Sigfox Modem Serial port
  Serial1.begin(9600);

  // Init LED
  pinMode(LED_BUILTIN, OUTPUT);

  // Initialize DHT Sensor
  dht.begin();

  if(Serial) Serial.println("");
}

// the loop function runs over and over again forever
void loop() { 
  // Wait a few seconds between measurements.
  delay(2000);

  // Reading temperature or humidity takes about 250 milliseconds!
  // Sensor readings may also be up to 2 seconds 'old' (its a very slow sensor)
  float h = dht.readHumidity();
  long hi = dht.readHumidity()*100; // we send humidity with 4 digits
  // Read temperature as Celsius (the default)
  float t = dht.readTemperature();
  long ti = dht.readTemperature()*10; // we send humidity with max 3 digits
  // Read temperature as Fahrenheit (isFahrenheit = true)
  float f = dht.readTemperature(true);
  long fi = dht.readTemperature(true)*10; // we send humidity max 4 digits

  // Check if any reads failed and exit early (to try again).
  if (isnan(h) || isnan(t) || isnan(f)) {
    if(Serial) Serial.println("Failed to read from DHT sensor!");
    return;
  }

  // Compute heat index in Fahrenheit (the default)
  float hif = dht.computeHeatIndex(f, h);
  // Compute heat index in Celsius (isFahreheit = false)
  float hic = dht.computeHeatIndex(t, h, false);

  if(Serial) Serial.print("Humidity: ");
  if(Serial) Serial.print(h);
  if(Serial) Serial.print(" %\t");
  if(Serial) Serial.print("Temperature: ");
  if(Serial) Serial.print(t);
  if(Serial) Serial.print(" *C ");
  if(Serial) Serial.print(f);
  if(Serial) Serial.print(" *F\t");
  if(Serial) Serial.print("Heat index: ");
  if(Serial) Serial.print(hic);
  if(Serial) Serial.print(" *C ");
  if(Serial) Serial.print(hif);
  if(Serial) Serial.println(" *F");

  // Normalising Data and preparing it to send to Sigfox-Soracom
  // Temperature can be negative and we assume they wouldn't be over 90 C (900) / 194 F (1940)
  //  as our sensor isn't used in extreme environment
  //  therefor if values are negative, we add 4096
  if(ti<0){
    ti = ti+4096;
  }
  if(fi<0){
    fi = fi+4096;
  }
  // As Humidity wouldn't be under 25% (Las Vegas goes as low as 30%), we will always get
  //  a number higher than 1000 and therefor do not need to process it
  
  // Compiling final Sigfox data
  int sorats;
  String sorat;
  if(FAHRENHEIT){
    sorats = fi;
  }else{
    sorats = ti;
  }
  // We normalize the data
  if(sorats < 10){
    sorat = "000"+String(sorats);
  }else if(sorats < 100){
    sorat = "00"+String(sorats);
  }else if(sorats < 1000){
    sorat = "0"+String(sorats);
  }else{
    sorat = String(sorats);
  }

  if(Serial) Serial.println("");
  if(Serial) Serial.print("Sending humidity and temperature values to Sigfox-Soracom: ");
  if(Serial) Serial.print("temperature:");
  if(Serial) Serial.print(sorat);
  if(Serial) Serial.print(" humidity:");
  if(Serial) Serial.println(hi);
  ATRC(); // Required by FCC
  Serial1.print("AT$SF=");
  ATsendsigfoxHEX(String(hi));
  ATsendsigfoxHEX(String(sorat));
  Serial1.println("");
  if(Serial) Serial.print("Module send command result: ");
  ReadWisolTx();

  if(Serial) Serial.println("");
  if(Serial) Serial.println("");


  // Wait for 12 mins before sending next values to Sigfox-Soracom
  for(i=0; i<72; i++){
    for(ic=0; ic<10; ic++){
      digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
      delay(500);                       // wait for a second
      digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
      delay(500);
    }

    // While we wait, print Humidity and Temperature values to the serial console if it is attached
    float h = dht.readHumidity();
    float t = dht.readTemperature();
    float f = dht.readTemperature(true);

    if (isnan(h) || isnan(t) || isnan(f)) {
      if(Serial) Serial.println("Failed to read from DHT sensor!");
      return;
    }

    float hif = dht.computeHeatIndex(f, h);
    float hic = dht.computeHeatIndex(t, h, false);

    if(Serial) Serial.print("Humidity: ");
    if(Serial) Serial.print(h);
    if(Serial) Serial.print(" %\t");
    if(Serial) Serial.print("Temperature: ");
    if(Serial) Serial.print(t);
    if(Serial) Serial.print(" *C ");
    if(Serial) Serial.print(f);
    if(Serial) Serial.print(" *F\t");
    if(Serial) Serial.print("Heat index: ");
    if(Serial) Serial.print(hic);
    if(Serial) Serial.print(" *C ");
    if(Serial) Serial.print(hif);
    if(Serial) Serial.println(" *F");
    
    if(Serial) Serial.print("Will send next Sigfox-Soracom message in ");
    if(Serial) Serial.print((72-i)*10);
    if(Serial) Serial.println(" seconds");
    if(Serial) Serial.println("");
    if(Serial) Serial.println("");
  }
}

//Get data from Wisol Module
String ReadWisol(){
   delay(200);
   if (Serial1.available()>0){
      while(Serial1.available()>0){
        if(Serial){ Serial.write(Serial1.read()); }else{ Serial1.read(); }
      }
    }
}

String ReadWisolTx(){
   delay(200);
   while(Serial1.available()==0){
       // we loop in here until the sigfox transmission ends.
   }
   delay(200);
   if (Serial1.available()>0){
     while(Serial1.available()>0){
       if(Serial){ Serial.write(Serial1.read()); }else{ Serial1.read(); }
     }
   }
}

void ATgetid(){
  delay(5);
  Serial1.println("AT$I=10");// Command to get ID
  delay(100);
}

void ATgetpac(){
  delay(5);
  Serial1.println("AT$I=11");// Command to get PAC
  delay(100);
}

void ATRC(){
  delay(5);
  Serial1.println("AT$RC");// writing AT command
  delay(100);
}

void ATsendsigfoxint(int data)
{
  //To transmit the wisol modules need to have the byte complete
  // on the int to string conversion if number is 3 digit the function will not
  //add the 0 on the left for example 258 decimal is 102 on HEX, but the module with  give you 
  // a parse error if you try to send AT$SF=102.. the correct way is AT$SF=0102
  // on the switch function  we detect the lenght of the conversion and add the zeroes to the left.
  
  String Sigfox="AT$SF="; 
  String tempdata=String(data,HEX);

  switch(tempdata.length())
  {
    case 1:
            Sigfox+="000"+String(data,HEX);
            break;
    case 2:
            Sigfox+="00"+String(data,HEX);
            break;
    case 3:
            Sigfox+="0"+String(data,HEX);
            break;
    case 4:
            Sigfox+=String(data,HEX);
            break;
    default:
            // no match
            break;
  }
  
  Serial.println("Data to send to sigfox "+Sigfox);
  
  Serial1.println(Sigfox);
  delay(100);
}
void ATsendsigfoxHEX(String data)
{
  // Function used to send a String to Sigfox-Soracom
  // This function does not perform init and completion of message
  //  it is useful when you'd like to send different pieces of data
  int messageLength = data.length();
  if(messageLength > 12) Serial.println("Message too long, only first 12 bytes will be sent");
  for (int i = 0; i < messageLength; i++) { Serial1.print(data.charAt(i), HEX); }
}
void ATsendsigfox(String data)
{
  // Function used to send a String to Sigfox-Soracom
  Serial1.print("AT$SF=");
  int messageLength = data.length();
  if(messageLength > 12) Serial.println("Message too long, only first 12 bytes will be sent");
  for (int i = 0; i < messageLength; i++) { Serial1.print(data.charAt(i), HEX); }
  Serial1.println("");
  delay(100);
}
```

Once your Arduino Micro has been programmed, open up the Arduino console to start your device

You should see your ID and PAC followed by a message confirming that your data has been transmitted.
As required by Sigfox, the Arduino will then wait for 12 minutes before transmitting additional data, meanwhile its LED will blink and it will show you the current Humidity and Temperature every 10 seconds.


# Step 8: Visualise data with Soracom Harvest
now that you've transmitted data, you can see it in Soracom Harvest.

- Check the checkbox on Sigfox Device and click 'Actions' -> 'Harvest Data'

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_harvest005.png)


- Harvest Screen:

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_harvest007.png)

You can activate automatic reload and you will now see your temperature data coming in every 10mins for as long as your Arduino Micro is running.


# Step 9: Activate data parser to automatically split between Humdity and Temprature data
As you now have data coming to Harvest, you can setup a "Binary data parser" which can transform your data on the fly.
The principle for the sensor we created is the following
0 to 9,999 is the temperature value
10,000,000 to 99,990,000 is humidity value
here's an example of how you can parse the data
`39700263` becomes `3970 0263` which we process as follow `3970/100 0263/10 = 39.70 26.30`

To set this up, go to the Soarcom console, then Menu and select the Sigfox devices Group page
In the Sigfox devices Group page open Soracom Air for Sigfox, enable Binary Parser Settings and add the following in the parser format: `temp:8:int:4:/10 humid:4:int:4:/100`

Click Save and you're done.

![screenshot](https://github.com/soracom/handson/blob/master/ultrasonic-sensor/image/g_sigfox_harvest006.png)


The next Sigfox-Soracom value that comes in will be automatically parsed and your Harvest graph will now reflect that change.