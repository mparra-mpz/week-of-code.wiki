* [Hardware Components](https://github.com/mparra-mpz/Week-Of-Code/wiki/Week-1:-Raspberry-Led-Control#hardware-components)
* [Software Components](https://github.com/mparra-mpz/Week-Of-Code/wiki/Week-1:-Raspberry-Led-Control#software-components)
* [Hardware Assembly](https://github.com/mparra-mpz/week-of-code/wiki/Week-1:-Raspberry-Led-Control#hardware-assembly)
* [Software Development](https://github.com/mparra-mpz/Week-Of-Code/wiki/Week-1:-Raspberry-Led-Control#software-development)

## Hardware Components
* [Raspberry Pi 1 Model B+](https://www.raspberrypi.org/products/raspberry-pi-1-model-b)
* [Assembled Pi T-Cobbler Plus](https://www.adafruit.com/product/2028)
* Breadboard
* Led
* 220[Ω] Resistance

## Software Components
* [Raspbian Stretch Lite](https://www.raspberrypi.org/downloads/raspbian)
* [Fritzing](http://fritzing.org/home)
* [Wiring Pi](http://wiringpi.com)

## Hardware Assembly
![Raspberry GPIO Map](https://github.com/mparra-mpz/week-of-code/blob/master/week-1/doc/img/gpio-numbers-pi2.png)

Connect the GPIO 21 to a 220[Ω] resistance, then connect the led's anode to the ground and finally connect the led's cathode to the 220[Ω] resistance.

![Hardware Assembly](https://github.com/mparra-mpz/week-of-code/blob/master/week-1/doc/img/week-1.png)

## Software Development
I suggest review the Raspberry Pi [documentation](https://www.raspberrypi.org/documentation) in case of problems with the Raspberry Pi. Wiring Pi [install documentation](http://wiringpi.com/download-and-install) is very easy to follow, so we won't spent time on that. I suggest use the command `gpio readall` to identify the GPIO scheme in the Wiring Pi configuration (In my case GPIO 21 is pin 29).

```c
// Wiring Pi library setup.
wiringPiSetup();

// Set pin GPIO 21 (pin 29) as output.
pinMode(29, OUTPUT);

// Turn on the GPIO 21.
digitalWrite(29, HIGH);

// Turn off the GPIO 21.
digitalWrite(29,  LOW);
```