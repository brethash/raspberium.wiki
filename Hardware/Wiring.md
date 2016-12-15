## Wiring Instructions
Please note, the pins referred to below are the actual numbered pins, not the GPIO label pins. GPIO pins are called out in parenthesis where applicable.
i.e. pin 31 (GPIO06).

### DHT22 Sensor Wiring
To wire up the DHT22 sensor, refer to the diagram below:

### BME280 Sensor Wiring
These instructions assume you have a premounted BME280 like the [adafruit](https://www.adafruit.com/product/2652) version.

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