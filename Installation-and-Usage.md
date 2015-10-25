Welcome to the satnogs-meteo wiki!

The meteo station can be deployed either standalone (direct communication with a RaspberryPi) or on an Arduino. The project supports both settings but the former is recommended.

# Prerequisites

 * your computer
 * a RaspberryPi computer with Raspbian flashed on its SD card
 * DHT22 temperature and humidity sensor, BMP180 pressure sensor
 * a cup of coffee! 
 * (for an Arduino Setup): an Arduino Board (prefferably Arduino UNO or Arduino Pro Micro)

_Optional_

 * Access to a 3D printer (to print the enclosure)
 * Solder (and soldering skills) to build a more robust structure

***

# Method 1 (Direct communication between sensors and RaspberryPi)

## Wiring the sensors on Raspberry Pi

A typical RaspberryPi board GPIO Pinout Can be found here: [https://en.wikipedia.org/wiki/Raspberry_Pi](here). 
We are going to use a RaspberryPi Model B for demonstration purposes

* Connect BMP180 by connecting the SDA and SCL pins to the respective pins of the Pi (GPIO2, GPIO3), (CAUTION!) Vin to +3.3V and GND to GND
* Connect DHT22 by connecting Vin to +5V, GND to GND, and DATA to GPIO4. Put a 10kΩ resistor between the power line and DATA line. 
* Connect GND(s)

## Configuring RaspberryPi

* Enable I2C Communication between RaspberryPi and GPIO pins (there are many guides on the Internet depending on your model; that show how to do it).
*  Configure a headless SSH login to your pi so you can access it from your PC. 
* SSH to your Pi via 
```
ssh user@pi-hosname #or your Pi's IP address 
``` 
where `user` is the name of your user and `pi-hostname` is the hostname of your Pi, which can be viewed via `cat /etc/hostname` (on the Pi)
 * Install python-pip,git and build-essential via `sudo apt-get install python-pip git build-essential`
 * Clone this repository via `git clone http://github.com/papachristoumarios/satnogs-meteo`
 * Install dependencies with the help of the `Makefile` via `sudo make install_dependencies`
 * Install the project (if you wish) with `sudo make install`
 * Build the module via `python setup.py install`
 * Run via
```
python /path-to-satnogs-meteo/server.py 
```

Add `--daemonized`, and `--arduino` command line args for running as daemon /arduino setup 

### Examples

1. `./server.py #runs on RPi (without Arduino)` 
2. `./server.py --daemonized #runs as daemon`
3. `./server.py --arduino #uses arduino to gather sensor data`



## Method 2 (Sensors > Arduino > PC)
### Wiring (for Arduino UNO)

1. Connect DHT22 VCC and GND pins to +5V and GND respectively to the Arduino Uno and DATA pin to Digital Pin 8 (or a pin of your choice, but, after doing so, change the `DHTPIN` constant to the sketch file.
1. Connect BMP180 VCC to 3.3V (CAUTION: not 5V), GND to GND and SDA, SCL to A4 and A5 pins respectively (used for I2C communication on the Uno)
1. Connect Arduino UNO to your PC via USB 

### Uploading Sketch to Arduino

* Install Arduino IDE via (on a Debian based Distro)
 ```     
$ sudo apt-get install arduino 
 ```
* Unzip and move the libraries under the `./arduino/third-party` to your libraries folder (usually `~/sketchbook/libraries`
* Open `./arduino/satnogs-meteo/satnogs-meteo.ino` and upload the sketch to arduino
*  When the sketch is uploaded to the board, check the Serial Monitor for an JSON-like output:
 ```
{ "temp" : "25.2", "hum": "47.2", "pres": "1000.05" }
 ```
* Great! Now the arduino board is set up

### Configuration
See Method 1. (You shall not enable I2C). If you wish direct communication between RxTx (instead of USB) you have to add a Logic Level Converter. 
Note that when you import the main library and create a `MeteoStation` instance, you must change the mode from predefined `rpi` to `arduino`, viz:
```
meteo_station = MeteoStation(mode='arduino')
```

***

## Final Steps

### 3D Printing the case
Some designs (remixed from Thingiverse) can be found under the `path-to-repo/designs` directory. So, heat up your 3D printer and get ready to go! 

### Adding a webcam stream via a `motion` server
Install `motion` and configure a server to run on a specific port (e.g. 8080)

### Final Assembly
Put the components (sensors, RaspberryPi etc.) in a secure case (a project box and a 3D printed enclosure was used) and set up the final assembly near your SatNOGs groundstation. You are ready to go!

 




