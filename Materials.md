This is a more in-depth guide about the materials required to successfully set up and operate the system.

I have also included recommendations about specific products that have been confirmed to work and ones that will likely work. You can find links at the bottom of the page if you want to get straight to buying.

- ### Raspberry Pi Pico
  - You can't really go wrong here. Pretty much any version from any site (Amazon, AliExpress, etc.), official or not, should theoretically work, just choose whatever is the cheapest option.
  - One thing to note is that not all options, especially the cheaper ones, include pre-soldered pins. You will need these pins to connect wires to, so ensure your option either comes with them pre-soldered, or you are comfortable soldering the pins yourself.
  - The system has not yet been tested with the Pico W, but it probably will work just as well. You can try using one (let me know how it goes) if you have one lying around, but the extra functionality is not needed by this project.
- ### Micro-USB cable **with data transfer!!**
  - *Very important!* Make sure your cable has data transfer functionality, otherwise, you will be unable to flash the program!
  - Some sellers will bundle in one of these cables with a purchase of a Pico, these will always have data functionality so if you don't have one, this might be the way to go.
- ### BNO055 sensor breakout
  - Currently, this is the only sensor supported by the system. I did choose this one for a reason instead of some lower-cost options like the MPU6050 and such because of its easy and reliable output of absolute positioning data. This makes the system simpler and more reliable.
  - I have tested and based the system on the Adafruit breakout of the BNO055, which integrates very well. You can try other breakouts but your mileage may vary.
- ### Jumper wires
  - You will need 10 female-to-female wires and 9 male-to-female wires. The breakdown of which wires will be needed for what is outlined in the [wiring guide](https://github.com/MylesAndMore/pico-fbw/wiki/Wiring).
  - Again, you can't really go wrong with wires. Find whatever is cheapest on your retailer of choice. You will almost certainly end up with many more wires than you actually need.
  - Try to find the shortest wires you can. Longer wires don't make any functional difference than shorter ones, it just makes cable management more manageable with the limited space you have inside an RC plane.
  - It is also possible to custom crimp or directly solder the wires, but I didn't go this route for simplicity and approachability. If you know how to do this, feel free to go that route, just make sure you follow the [wiring guide](https://github.com/MylesAndMore/pico-fbw/wiki/Wiring).
- ### Switch
  - A switch on your transmitter and corresponding channel on your receiver are required both to power the system as well as to switch between its various modes.

***

I have provided some links below to products that are confirmed to work with the system.
Please note that I have used Amazon (US) as the retailer for convenience's sake, feel free to find an equivalent on a retailer of your choice if you wish to do so.

- ### Raspberry Pi Pico
  - [Pre-soldered + USB cable](https://www.amazon.com/Adeept-Raspberry-Pre-Soldered-Microcontroller-Development/dp/B0B8MYJ9C3)
  - [Board only](https://www.amazon.com/seeed-studio-Raspberry-Microcontroller-Dual-core/dp/B08TQSDP28)
- ### [BNO055 Adafruit breakout](https://www.amazon.com/Adafruit-Absolute-Orientation-Fusion-Breakout/dp/B017PEIGIG)
  - This one is *not* pre-soldered, I unfortunately couldn't find a pre-soldered module, although this one isn't very hard to solder compared to the Pico.
- ### [Jumper wires](https://www.amazon.com/dp/B07GD1XFWV)
  - Select the "Assorted" option if it isn't already, and see details about length above.

Please [open an issue](https://github.com/MylesAndMore/pico-fbw/issues/new) (tag documentation) if any links are not working or you have a suggestion for a better product to use!
