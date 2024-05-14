_This page only applies to those building their own pico-fbw based setup, not for users of the pico-fbw board._

So, you want to get started implementing the project. That's great!
This step gets a bit complicated but it's also one of the most important, so take your time and double-check your work.

Do note that this wiring only applies to the default pin mappings; if you choose to modify any pin locations via the config editor, use them instead.

This [interactive pinout](https://pico.pinout.xyz/) of the Pico may be useful in locating the correct pins.

A given list item is formatted as:

- **PIN** _wire type_ (device, if applicable) [number of connections, if applicable] : **\<pin on Pico\>**
  - _f2f_ signifies a female-to-female jumper wire and _m2f_ signifies a male-to-female jumper wire.

Happy wiring!

- ### Power

  - **VIN** _f2f_ (Pico) : **VSYS**
    - Connect a source of power (1.8-5.5V) to **VSYS** on the Pico.
    - The easiest option would be the 5V pin from your mode switch channel.
  - **GND** _f2f_ (Pico) : **GND**
    - Similarly to **VIN**, connect a common ground to any of the Pico's **GND** pins.
    - Again, the easiest option would be the ground pin from your mode switch channel.
  - **VIN** _f2f_ (AAHRS) : **3V3**
    - Connect the **VIN** (it might also be called VCC, etc.) of all AAHRS devices to the correct power supply on the Pico, likely 3.3V on the **3V3** pin.
    - Ensure you use the correct voltage for your devices! Most IMU and barometer modules tend to use 3.3V, but not always.
  - **GND** _f2f_ (AAHRS) : **GND**
    - Connect the **GND** of your AAHRS devices to any available **GND** pin on the Pico.
  - **VIN** _f2f_ (GPS) : **3V3**
    - Connect the **VIN** of your GPS module (if you are using one) to the correct power supply on the Pico.
    - Again, this will likely be on **3V3**, but check for your specific module!
  - **GND** _f2f_ (GPS) : **GND**
    - Connect the **GND** of your GPS to any available **GND** pin on the Pico.
  - **VIN** _m2f_ (servos) [3] : _N/A_
    - These connections are not made to the Pico! Connect each of your servos' **VIN**/**VCC**/etc. to a supply of power,
    likely where it would have been plugged in on your receiver. Usually, the middle/red wire tends to be power on servos.
  - **GND** _m2f_ (servos) [3] : _N/A_
    - Similarly to above, connect each of the servos' **GND** connections to the available ones on your receiver.
    This is usually the outer brown/black wire on servos.

- ### Input

  - **SDA** _f2f_ (AAHRS) : **GP16**
    - Connect the **SDA** of all AAHRS devices to **GP16** pin on the Pico.
  - **SCL** _f2f_ (AAHRS) : **GP17**
    - Connect the **SCL** of all AAHRS devices to **GP17** pin on the Pico.
  - **Aileron** _f2f_ : **GP1**
    - These input pins are going from the signal pin for the respective channel (in this case aileron) to the respective GPIO pin on the Pico.
    - If you don't know which pin on your receiver is the signal pin, connect your servo as you normally would to the row of pins.
    Whichever pin on the receiver is contacting the signal wire (usually orange, yellow, beige, or blue) is your signal pin.
  - **Elevator** _f2f_ : **GP3**
  - **Rudder** _f2f_ : **GP5**
  - **Throttle** _f2f_ : **GP7**
  - **Switch** _f2f_ : **GP9**
    - This should be connected to the signal pin of a switch, either 2-position or 3-position with 3-position being recomended.

- ### Output

  - **Aileron/Left Elevon** _m2f_ : **GP2**
    - These output pins are going from the GPIO pin for the respective channel to its respective servo signal pin (usually orange, yellow, beige, or blue).
    - Depending on what type of aircraft you are flying, this will either be connected to an **Aileron** or a **Left Elevon** servo.
    Ensure to change the **Control Mode** in the config to reflect the correct type of aircraft!
  - **Elevator/Right Elevon** _m2f_ : **GP4**
    - Similar to the last entry, this will either be connected to an **Elevator** or **Right Elevon** servo depending on the **Control Mode**.
  - **Rudder** _m2f_ : **GP6**
    - If using the _Flying Wing_ or _Rudderless_ **Control Mode**, this may be left disconnected.
  - **ESC** _m2f_ : **GP8**
    - For a non-_Autothrottle_ **Control Mode**, this may be left disconnected.
  - **Drop** _m2f_ : **GP10**
    - If not utilizing the payload/drop functionality, this may be left disconnected.

Phew! That was a lot, but you made it through! Let's move on to your [first boot](https://github.com/pico-fbw/pico-fbw/wiki/First-Boot-&-Calibration).
