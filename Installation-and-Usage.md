Welcome to the satnogs-meteo wiki!

# Prerequisites

 * your computer
 * a RaspberryPi computer with Raspbian flashed on its SD card
 * an Arduino Board (prefferably Arduino UNO)
 * DHT22 temperature and humidity sensor, BMP180 pressure sensor
 * a cup of coffee! 

# Hardware Setup

## Wiring (for Arduino UNO)

1. Connect DHT22 VCC and GND pins to +5V and GND respectively to the Arduino Uno and DATA pin to Digital Pin 8 (or a pin of your choice, but, after doing so, change the `DHTPIN` constant to the sketch file.
1. Connect BMP180 VCC to 3.3V (CAUTION: not 5V), GND to GND and SDA, SCL to A4 and A5 pins respectively (used for I2C communication on the Uno)
1. Connect Arduino UNO to your PC via USB 

## Uploading Sketch to Arduino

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

## Configuring RaspberryPi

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
 * Run `bokeh-server` and then `satnogs-meteo` (or `satnogs-meteo --daemonized` to run as daemon). The python executable is symlinked to `/usr/bin/satnogs-meteo`

More to be added soon! 