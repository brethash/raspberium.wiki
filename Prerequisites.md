## Recommended Laravel 5.3 Basic Prerequisites
* Apache
* MySQL
* PHP 7.x
* OpenSSL PHP Extension
* Mbstring PHP Extension
* Tokenizer PHP Extension
* XML PHP Extension
* mcrypt PHP Extension
* [Composer](https://getcomposer.org/)
* [Official Laravel Server Installation Requirements](https://laravel.com/docs/5.3/installation)

## Raspberium Prerequisites

### DHT22 Option
* The [loldht](https://github.com/brethash/lol_dht22) library for the DHT22 sensor. This is my fork. The main difference is my fork has a reduced  sleep time to speed this sucker up. Woo! 
  * Make sure the script is installed at `/usr/bin/loldht`.
  * Make sure the www-data (or your apache user) has access to the loldht executable!
* The [GPIO utility library](https://projects.drogon.net/raspberry-pi/wiringpi/the-gpio-utility/) to interact with the GPIO pins on the Raspberry Pi.

### BME280 Option
* The [Official Bosch Sensortec BME280 sensor driver](https://github.com/BoschSensortec/BME280_driver).
