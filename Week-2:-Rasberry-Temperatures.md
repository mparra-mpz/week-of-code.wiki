* [Hardware Components]()
* [Software Components]()
* [Software Development]()

## Hardware Components
* [Raspberry Pi 1 Model B+](https://www.raspberrypi.org/products/raspberry-pi-1-model-b)

## Software Components
* [Raspbian Stretch Lite](https://www.raspberrypi.org/downloads/raspbian)
* [gspread](https://github.com/burnash/gspread)
* [oauth2client](https://github.com/google/oauth2client)
* [Google Spreadsheet](https://www.google.com/intl/es-419_cl/sheets/about)

## Software Development
In this project I sent cpu and gpu temperatures in the Raspberry Pi B+ to a google spreadsheet, first you need to get a signal credential from google, read this excelent [tutorail](http://gspread.readthedocs.io/en/latest/oauth2.html) to learn how to get the credential. After that you need to install `gspread` and `oauth2client`, I advice to use `pip` to install this python modules.

```
sudo apt-get install python-pip
sudo pip install gspread
sudo pip install --upgrade oauth2client
```