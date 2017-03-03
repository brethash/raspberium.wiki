## Wiring Instructions
Please note, the pins referred to below are the actual numbered pins, not the GPIO label pins. GPIO pins are called out in parenthesis where applicable.
i.e. pin 31 (GPIO06).

### BME280 Sensor Wiring
These instructions assume you have a premounted BME280 that supports the I2C interface like the [this one](https://smile.amazon.com/gp/product/B01LETIESU) version.

* Connect the Vin pin on the BME280 to pin 1 on the Pi header.
* Connect the GND pin on the BME280 to pin 6 on the Pi header.
* Connect the SCL pin on the BME280 to pin 3 (SDK) on the Pi header.
* Connect the SDA pin on the BME280 to pin 5 (SDO) on the Pi header.

### Relay Wiring
This part may differ based on your specific relay setup, however most relay boards I've seen run off of 5V power.

* Wire the 5V power wire to pin 2 on the Pi header.
* Wire the GND to pin 6 on the Pi header.
* To wire the individual relay triggers, connect them to open GPIO pins. I recommend starting with pin 31 (GPIO06) to keep things simple. For example, relay 1 to pin 31 (GPIO06), relay 2 to pin 33 (GPIO13), etc.


### Optional: Touchscreen wiring
This is the easiest one. Three simple steps:

1. Connect the ribbon cable supplied with the touchscreen to the screen connector on the Pi. Make sure the cable is firmly seated in connetors on both the touchscreen board and the Pi.
2.  Mount the Pi to the touchscreen board with the supplied standoff screws.
3. Connect the positive wire from the touchscreen to pin 4 on the Pi header and the negative wire to pin 9 on the Pi header.

Done.

* Check out the [Notes](https://github.com/brethash/raspberium/wiki/Notes) page for an overview of the Raspberry Pi GPIO layout.