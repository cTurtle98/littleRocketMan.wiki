these are the parts used for this project

* Adafruit Feather M0 Adalogger
    * main brain of the project
    * chose this one because its small and has the sd card slot on board
    * [Buy on Adafruit](https://www.adafruit.com/product/2796) ~$20

* Lithium Ion Polymer Battery - 3.7v 500mAh
    * battery to run the thing while its in the rocket
    * this is the highest capacity battery adafruit sells with the right connector
    * [Buy on Adafruit](https://www.adafruit.com/product/1578) ~$8

* MPL3115A2 - I2C Barometric Pressure/Altitude/Temperature
    * i2c sensor package for logging to sd card
    * one of the cheapest sensor packages adafruit sells that would be interesting data for rockets
    * [Buy on Adafruit](https://www.adafruit.com/product/1893) ~$10

* SanDisk Ultra 32GB microSDHC UHS-I Card
    * max size that still works with fat32 (arduino SD library does not work with exfat)
    * good fast card that can probably handle a write every 10 miliseconds
    * [Buy on Amazon](http://a.co/h2Oo6sv) ~$12

* ESP8266 esp-05 serial wifi board
    * for accessing the serial console of the feather over wifi
    * flashed with custom firmware: [ESP-Link](https://github.com/jeelabs/esp-link) (you need a usb to TTL adapter to flash this)
    * [Buy on Ebay](https://www.ebay.com/sch/i.html?&_nkw=esp8266+esp-05) ~$3

* U.FL wifi antenna 2.4ghz
    * for esp-05 (required as board has no internal antenna)
    * most kits come with 2 but you only need one so if your making multiple littleRocketMan's get half as many of these
    * [Buy on Ebay](https://www.ebay.com/sch/i.html?_nkw=u.fl+wifi+antenna+-sma) ~$2