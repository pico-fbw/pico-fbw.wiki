So, you want to get started implementing the project. That's great! Here is a quick guide on how to wire up everything correctly. It can get a bit complicated, so take your time and double-check your work. Do note that this wiring only applies to the pre-compiled binaries; if you chose to build the project yourself and modify any pin values, use those instead.

This [interactive pinout](https://pico.pinout.xyz/) of the Pico may be useful in locating the correct pins.

A given list item is formatted as:
- **PIN** _wire type_ (device, if applicable) [number of connections, if applicable] : **\<pin on Pico\>**
  - _f2f_ signifies a female-to-female jumper wire and _m2f_ signifies a male-to-female jumper wire.

***

- ### Power
  - **VIN** _f2f_ (Pico) : **VSYS**
    - Connect a source of power to **VSYS** on the Pico. The easiest source will likely be a spare 5V pin on your receiver that would normally be used to power a servo.
    - Note that if you are using this approach of powering the Pico from a spare channel on your receiver if that channel can be mapped to a switch, consider using that as the mode switch (pin info below).
  - **GND** _f2f_ (Pico) : **GND**
    - Similarly to **VIN**, connect a ground source to any of the Pico's **GND** pins.
  - **VIN** _f2f_ (IMU) : **3V3**
    - Connect the **VIN** (it might also be called VCC, etc.) of your IMU to the correct power supply on the Pico, likely 3.3V on the **3V3** pin.
  - **GND** _f2f_ (IMU) : **GND**
    - Connect the **GND** of your IMU to any available **GND** pin on the Pico.
  - **VIN** _m2f_ (servos) [3] : _N/A_
    - These connections are not made to the Pico! Connect each of your servos' **VIN**/**VCC**/etc. to a supply of power, likely exactly where it would have been plugged in on your receiver. Usually, the middle/red wire tends to be this on servos.
  - **GND** _m2f_ (servos) [3] : _N/A_
    - Similarly to above, connect each of the servos' **GND** connections to the available ones on your receiver. This is usually an outer brown/black wire on servos.
- ### Input
  - **SDA** _f2f_ (IMU) : **I2C0_SDA**
    - Connect the **SDA** pin of your IMU to any of the **I2C0_SDA** pins on the Pico.
    - I used **GP8**, but there are many different options, use the link I provided above to look them up if you wish.
  - **SCL** _f2f_ (IMU) : **I2C0_SCL**
    - Connect the **SCL** pin of your IMU to any of the **I2C0_SCL** pins on the Pico.
    - I used **GP9**.
  - **INPUT_AIL_PIN** _f2f_ : **GP1**
    - These input pins are going from the signal pin for the respective channel (in this case aileron) to the respective GPIO pin on the Pico.
    - If you don't know which channels correspond to which control surfaces, you can simply go through and unplug different inputs while testing them to eliminate options.
    - If you don't know which pin is the signal pin, connect your servo as you normally would to the row of pins. Whichever pin on the reciever is contacting the signal wire (usually orange, yellow, beige, or blue) is your signal pin.
  - **INPUT_ELEV_PIN** _f2f_ : **GP3**
  - **INPUT_RUD_PIN** _f2f_ : **GP5**
  - **MODE_SWITCH_PIN** _f2f_ : **GP7**
    - If you are not using a mode switch, make sure you update your [configuration](https://github.com/MylesAndMore/pico-fbw/wiki/Configuring) to avoid any errors! 
- ### Output
  - **SERVO_AIL_PIN** _m2f_ : **GP2**
    - These output pins are going from the GPIO pin for the respective channel to its respective servo signal pin (usually orange, yellow, beige, or blue).
  - **SERVO_ELEV_PIN** _m2f_ : **GP4**
  - **SERVO_RUD_PIN** _m2f_ : **GP6**

Phew! That was a lot, but you made it through! Let's move on to your [first boot](https://github.com/MylesAndMore/pico-fbw/wiki/First-Boot-&-Calibration).
