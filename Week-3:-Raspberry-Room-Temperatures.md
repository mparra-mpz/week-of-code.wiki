* [Hardware Components](https://github.com/mparra-mpz/week-of-code/wiki/Week-3:-Raspberry-Room-Temperatures#hardware-components)
* [Software Components](https://github.com/mparra-mpz/week-of-code/wiki/Week-3:-Raspberry-Room-Temperatures#software-components)
* [Hardware Assembly](https://github.com/mparra-mpz/week-of-code/wiki/Week-3:-Raspberry-Room-Temperatures#hardware-assembly)
* [Software Development](https://github.com/mparra-mpz/week-of-code/wiki/Week-3:-Raspberry-Room-Temperatures#software-development)

## Hardware Components
* [Raspberry Pi 1 Model B+](https://www.raspberrypi.org/products/raspberry-pi-1-model-b)
* [Arduino One R3](https://store.arduino.cc/usa/arduino-uno-rev3)
* [Temperature Sensor TMP36GZ](http://www.mcielectronics.cl/shop/product/sensor-de-temperatura-tmp36-10750?search=tmp36)
* Breadboard

## Software Components
* [Raspbian Stretch Lite](https://www.raspberrypi.org/downloads/raspbian)
* [Arduino IDE](https://www.arduino.cc/en/main/software)
* [Fritzing](http://fritzing.org/home)
* [gspread](https://github.com/burnash/gspread)
* [oauth2client](https://github.com/google/oauth2client)
* [pySerial](https://pythonhosted.org/pyserial)
* [Google Spreadsheet](https://www.google.com/intl/es-419_cl/sheets/about)

## Hardware Assembly
![](https://github.com/mparra-mpz/week-of-code/blob/master/week-3/doc/img/week-3.png)
As we can see in the previous image the connection is very simple,  in the tmp36gz sensor the left leg should be connected to the power (5 [V]), the right leg to the ground and the middle leg to the analog port 0. The raspberry and the arduino will be connected with a USB cable.

## Software Development