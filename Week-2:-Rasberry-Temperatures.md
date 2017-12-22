* [Hardware Components](https://github.com/mparra-mpz/week-of-code/wiki/Week-2:-Rasberry-Temperatures#hardware-components)
* [Software Components](https://github.com/mparra-mpz/week-of-code/wiki/Week-2:-Rasberry-Temperatures#software-components)
* [Software Development](https://github.com/mparra-mpz/week-of-code/wiki/Week-2:-Rasberry-Temperatures#software-development)

## Hardware Components
* [Raspberry Pi 1 Model B+](https://www.raspberrypi.org/products/raspberry-pi-1-model-b)

## Software Components
* [Raspbian Stretch Lite](https://www.raspberrypi.org/downloads/raspbian)
* [gspread](https://github.com/burnash/gspread)
* [oauth2client](https://github.com/google/oauth2client)
* [Google Spreadsheet](https://www.google.com/intl/es-419_cl/sheets/about)

## Software Development
In this project I sent cpu and gpu temperatures in the Raspberry Pi B+ to a google spreadsheet, first you need to get a signal credential from google, read this excelent [tutorial](http://gspread.readthedocs.io/en/latest/oauth2.html) to learn how to get the credential. 
**Important note: The signal credential will generate a "fake" e-mail, make sure share your spreadsheet with this fake mail.**

After that you need to install `gspread` and `oauth2client`, I advice to use `pip` to install this python modules.

```
sudo apt-get install python-pip
sudo pip install gspread
sudo pip install --upgrade oauth2client
```

You can get the cpu temperature from the file `/sys/class/thermal/thermal_zone0/temp`. For the gpu temperature you must execute the following command `/opt/vc/bin/vcgencmd measure_temp`.

```python
# Stablish connection with google docs.
scope = ["https://spreadsheets.google.com/feeds"]
credentials = ServiceAccountCredentials.from_json_keyfile_name(credential_file, scope)
connection= gspread.authorize(credentials)
# Select the spreadsheet and worksheet.
spreadsheet = connection.open("Raspberry")
worksheet = spreadsheet.get_worksheet(0)
# Publish the information in the worksheet.
worksheet.append_row((timestamp, cpu, gpu))
```

You can run the application in different ways, for example: `python gspread-temperatures.py -f ~/CODE/raspberry-pi-cd4c80393fcc.json`.

My final result looks like:

![](https://github.com/mparra-mpz/week-of-code/blob/master/week-2/doc/Temperature.png)

You can check the current status in this [link](https://docs.google.com/spreadsheets/d/1JZ8Gv75OLrok0jaIdykqPIRpjI7GIHZWL6rRuJYjQsg/edit?usp=sharing)