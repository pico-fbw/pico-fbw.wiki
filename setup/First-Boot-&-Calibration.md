Wait! I know that you've wired everything up (great job, by the way), but don't plug in your battery quite yet!
There are a few things you should know before powering the system on and using it.

**Flash the firmware:** You need to download and install the pico-fbw firmware onto your Pico.
The [latest release](https://github.com/pico-fbw/pico-fbw/releases/latest) can always be found on GitHub.
Download the file named `pico-fbw.uf2`.

Once downloaded, the easiest way to install this onto your Pico is to use `BOOTSEL` mode.
Simply hold down the white button labeled `BOOTSEL` while plugging the Pico into a computer.

Not all USB cables are capable of transferring data, some can only handle power. If the Pico never shows up, try another cable.

After a few seconds, the Pico will show up as a USB drive.
To install pico-fbw, simply copy `pico-fbw.uf2` onto this "drive".
The Pico will automatically reboot, and once you see the Pico's green LED turn on, unplug the Pico, and the installation is complete!

**Calibration:** On the first boot of the system, it will automatically begin the calibration of some items.
This initial calibration is mandatory and its completion is required for the system to pass its self-test on every boot.

There are three main steps to this initial calibration, each to ensure the best performance of a specific subsystem.
We'll go over these in the order that they'll occur in. I suggest to read through the steps first, then perform them on your own aircraft.

### PWM Calibration

- To prepare for this calibration, you should first power on your transmitter, and ensure all of your flight control inputs (aileron, elevator, and rudder)
  are centered, that your throttle is off (0%), and that your mode switch is set to the bottom-most position.
  **Please double-check this step!** Whatever state your controls are in now is what the system will assume is zero deflection on the flight controls;
  aircraft instability can occur from an improper calibration on this step.
- A few seconds after being powered on, calibration will automatically begin.
  Either a message will be shown on the display indicating this, or the LED will blink rapidly.
  Do **NOT** touch the transmitter at this time! If you do happen to, power off the system immediately and try again, as this can cause problems later on.
- After this time has elapsed, the display should show full progress/the LED should become steady, and the calibration is complete. Great job!
- If the display shows an error, or the LED continues to blink, consult the [error codes guide](https://github.com/pico-fbw/pico-fbw/wiki/Error-Codes).

### Throttle Detent Calibration

- The throttle detent calibration will only launch if the system is configured into an _Autothrottle_-enabled _Control Mode_.
- This calibration will launch shortly after the previous, so your throttle should still be at 0%.
- If your ESC chimes (emits a few short beeps) when it's been enabled, wait until you hear this before continuing.
  Otherwise, proceed when you see a message indicating a thrust selection on the display, or the LED begins to blink rapidly again.
- First, slowly increase your throttle up from 0% until your motor begins to turn.
  Stop immediately when this happens, and after a few seconds, the motor will come to a halt.
- Now, do the same, but instead of idle thrust, set _MCT_ (max continuous thrust).
  This is the maximum thrust that the system will be allowed to hold for an extended amount of time.
  Choose a value that provides a good balance between thrust output and motor longevity.
- After the motor comes to a halt again, complete this once more but with absolute maximum thrust.
  This is the maximum thrust that the system will ever set for a short period of time (default of 10 seconds).
- Once the motor comes to a stop, reset the throttle back to 0%, and you're done! Great job, once again.
- Again, if any errors are shown, consult the [error codes guide](https://github.com/pico-fbw/pico-fbw/wiki/Error-Codes).

### AAHRS Calibration

- This calibration will launch shortly after the previous.
  As usual, you'll see a either a message on the display or a blinking LED to signify its beginning.
  This calibration has three steps:
- Gyroscope Calibration
  - Similar to PWM calibration, do **NOT** touch the aircraft during this calibration!
  - That's all you need to do. Nothing. Just wait.
  - You'll know this step is complete when the display signifies it's time for the next step, or when the LED begins to blink faster.
- Accelerometer Calibration
  - You'll need to rotate the aicraft through 12 different positions, four on each axis, in 90 degree increments.
    - The system will detect when you've moved the aircraft, and wait until it is still to record a position.
    - You'll know a position is being recorded when the display indicates so, or when the LED quickly flashes a few times.
    - After the display requests the next position or the LED returns to a slower blinking, you may move to the next position.
  - Roll axis:
    - (1) To begin, move the aicraft to a flat and level surface, and wait for the position to be recorded.
    - (2) Now, rotate it 90 degrees to the right on its roll axis. The right wing should be facing the ground, and the left wing pointing straight up.
    - (3) Next, rotate it another 90 degrees to the right. It should now be upside down.
    - (4) Finally, rotate it 90 degrees to the right one more time so that the right wing is now pointing straight up, and the left wing is facing the ground.
  - Pitch axis:
    - (5) Move the aircraft back to its flat and level position, and wait for it to be recorded.
    - (6) Pitch it 90 degrees forward, so the nose faces the ground and the tail points straight up.
    - (7/8) Repeat this twice more, as with the roll axis.
  - Yaw axis:
    - (9) Move the aircraft back to its flat and level position, and wait for it to be recorded.
    - (10/11/12) Yaw it (spin the aircraft whilst it is flat on the ground) 90 degrees to the right, and repeat this three times more.
  - Phew! That was a lot. Almost done!
- Magnetometer Calibration
  - Slowly rotate the aicraft fully on each axis.
    - For example, on the roll axis, rotate the aircraft through a (very slow) barrel roll.
    - Repeat this for each axis.
  - Repeat these rotations until either the display indicates calibration is complete, or the LED becomes steady.
    - This could take quite a few minutes, be patient! The system needs lots of data in order to select the best possible parameters for your aicraft.

Well done! Give yourself a pat on the back.
At this point, your aicraft is now flyable, but I recommend reading the [Quick Start](https://github.com/pico-fbw/pico-fbw/wiki/Quick-Start) guide before you get up in the air.
