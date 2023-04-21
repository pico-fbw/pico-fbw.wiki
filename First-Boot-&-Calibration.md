Wait! I know that you've wired everything up (great job by the way), but don't plug in your battery quite yet! There are a few things you should know before powering the system on and using it.

- On the first boot of the system, it will automatically go into calibration mode. This first calibration is mandatory and required for the system to pass its self test on any boot.
  - To prepare for this calibration, you should first power on your transmitter, and ensure all of your flight control inputs are centered (aileron, elevator, and rudder) and that your mode switch (if you are using one) is set to the off/bottom-most position.
    - If your transmitter has a screen where you can view inputs, it may also be helpful to check and make sure the controls are in the right positions there (middle should likely be a value of 1500 or 1.5 and the switch should be a value of 1000 or 1).
  - Once you have confirmed all controls are in these positions, you may now power on the system by plugging in your battery. The Pico's status LED should illuminate, and all connected servos should move a small amount to self-test.
  - After a few seconds, the Pico's LED should begin flashing rapidly, which indicates calibration is underway. If you are using a prebuilt binary, the calibration should take about 4-5 minutes. Do **NOT** touch the transmitter at this time! If you do happen to, power off the system immediately as it may cause problems later.
  - After this time has elapsed, you should observe the LED become steady again. This means the system has completed the calibration successfully. If the LED is still flashing, please refer to our [error codes guide](https://github.com/MylesAndMore/pico-fbw/wiki/Error-Codes) to troubleshoot the problem.
  - Great job! You're done with the hardest parts, it's all smooth air from here. Continue reading to learn about the other calibration you must complete before flying.

- If you are using the BNO055 IMU unit, it requires a calibration of its own. 
  - The first step of calibration is to simply leave the sensor still and level, which should have already been satisfied during the previous calibration.
  - The next step is to move the sensor (and therefore your aircraft) in a figure eight pattern a few times to complete calibration (of the compass). Once you have completed this process, your IMU should be good to go!

- do pid calibration guide once that's a thing lol
