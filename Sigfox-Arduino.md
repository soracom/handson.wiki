# Introduction
You will how to program an Arduino board to read sensor data, send and visualise it using Sigfox network and Soracom Harvest.


# Preparation
- Arduino Micro
- Solder-less Breadboard
- DHT11 Temperature and Humidity Sensor
- Wisol Sigfox Module Breakout
- 9 x Jumper wires

# Step 1: Download and install Arduino IDE
You can download it here [Arduino IDE](https://www.arduino.cc/en/main/software)

# Step 2: Install additional library
We will use the Adafruit DHT library which you can install as follow
In Arduino IDE Click on Sketch > Include Library > Manage Libraries
There you can search for DHT and should the Adafruit DHT library
Click on it and install it

# Step 3: Wire your Arduino, Sensor and Wisol Sigfox module. Connect Antenna to module.
You will now wire your Arduino Micro together with DHT11 sensor and Wisol Sigfox module.
Please be especially careful with the placement of red and black wires as a mistake could break the electronics.

You can wire everything as follow:
![Arduino_Wisol_DHT11_Breadboard](_imgs_sigfox/Adruino_Micro_SeaSlugLabs_Sigfox_DHT11_bb.png)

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

#Step 4: Register your module on Soracom interface
Go to the Soracom console, click on the menu, open up Sigfox page.
Register your module using your ID and PAC.

#Step 5: Create a devices group and activate Harvest service
In Soracom console, click on the menu, open up Sigfox Group page.
Create a group and in that group, activate Harvest

#Step 6: Re-program your Arduino Micro to read and transmit sensor data
Now that your device has been registered, it can transmit data.

Re-program your device with the following code:

```
/*
 * Soracom Sigfox Workshop
 */
#include <DHT.h>

#define DHTPIN            12         // Pin which is connected to the DHT sensor.

// Uncomment the type of sensor in use:
//#define DHTTYPE           DHT11     // DHT 11 
#define DHTTYPE           DHT22     // DHT 22 (AM2302)
//#define DHTTYPE           DHT21     // DHT 21 (AM2301)

//Set to 1 if you would like temperature in Fahrenheit
#define FAHRENHEIT 0

DHT dht(DHTPIN, DHTTYPE);
int i;

void setup() {
  // Init debug Serial port
  Serial.begin(115200);
  while (!Serial) {};

  // Init Sigfox Modem Serial port
  Serial1.begin(9600);

  // Init LED
  pinMode(LED_BUILTIN, OUTPUT);

  // Initialize DHT Sensor
  dht.begin();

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
  // Wait a few seconds between measurements.
  delay(2000);

  // Reading temperature or humidity takes about 250 milliseconds!
  // Sensor readings may also be up to 2 seconds 'old' (its a very slow sensor)
  float h = dht.readHumidity();
  int hi = dht.readHumidity()*10; // we send humidity with 4 digits
  // Read temperature as Celsius (the default)
  float t = dht.readTemperature();
  int ti = dht.readTemperature()*10; // we send humidity with max 3 digits
  // Read temperature as Fahrenheit (isFahrenheit = true)
  float f = dht.readTemperature(true);
  int fi = dht.readTemperature(true)*10; // we send humidity max 4 digits

  // Check if any reads failed and exit early (to try again).
  if (isnan(h) || isnan(t) || isnan(f)) {
    Serial.println("Failed to read from DHT sensor!");
    return;
  }

  // Compute heat index in Fahrenheit (the default)
  float hif = dht.computeHeatIndex(f, h);
  // Compute heat index in Celsius (isFahreheit = false)
  float hic = dht.computeHeatIndex(t, h, false);

  Serial.print("Humidity: ");
  Serial.print(h);
  Serial.print(" %\t");
  Serial.print("Temperature: ");
  Serial.print(t);
  Serial.print(" *C ");
  Serial.print(f);
  Serial.print(" *F\t");
  Serial.print("Heat index: ");
  Serial.print(hic);
  Serial.print(" *C ");
  Serial.print(hif);
  Serial.println(" *F");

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
  int soraint;
  if(FAHRENHEIT){
    soraint = fi;
  }else{
    soraint = ti;
  }

  Serial.println("");
  Serial.println("Sending temperature data to Sigfox-Soracom:");
  ATsendsigfoxint(soraint);
  Serial.print("Module send command result: ");
  ReadWisolTx();

  Serial.println("");
  Serial.println("");


  // Wait for 10mins before sending next Sigfox message
  for(i=0; i<300; i++){
    digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
    delay(1000);                       // wait for a second
    digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
    delay(1000);

    float h = dht.readHumidity();
    float t = dht.readTemperature();
    float f = dht.readTemperature(true);

    // Check if any reads failed and exit early (to try again).
    if (isnan(h) || isnan(t) || isnan(f)) {
      Serial.println("Failed to read from DHT sensor!");
      return;
    }

    // Compute heat index in Fahrenheit (the default)
    float hif = dht.computeHeatIndex(f, h);
    // Compute heat index in Celsius (isFahreheit = false)
    float hic = dht.computeHeatIndex(t, h, false);

    Serial.print("Humidity: ");
    Serial.print(h);
    Serial.print(" %\t");
    Serial.print("Temperature: ");
    Serial.print(t);
    Serial.print(" *C ");
    Serial.print(f);
    Serial.print(" *F\t");
    Serial.print("Heat index: ");
    Serial.print(hic);
    Serial.print(" *C ");
    Serial.print(hif);
    Serial.println(" *F");
    
    Serial.print("Will send next Sigfox-Soracom message in ");
    Serial.print((300-i)*2);
    Serial.println(" seconds");
    Serial.println("");
    Serial.println("");
  }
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

String ReadWisolTx(){
   delay(200);
   while(Serial1.available()==0){
       // we loop in here until the sigfox transmission ends.
   }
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

void ATRC()
{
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
```

Once your Arduino Micro has been programmed, open up the Arduino console to start your device

You should see your ID and PAC followed by a message confirming that your data has been transmitted.
As required by Sigfox, the Arduino will then wait for 10minutes before transmitting additional data, meanwhile its LED will blink and it will show you the current Humidity and Temperature every 2 seconds.


#Step 7: Visualise data with Soracom Harvest
now that you've transmitted data, you can see it in Soracom Harvest
Go to the Sigfox page, select your device and click on Action > Harvest Data

You can activate automatic reload and you will now see your temperature data coming in every 10mins for as long as your Arduino Micro is running.