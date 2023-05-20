Wait! I know that you've wired everything up (great job by the way), but don't plug in your battery quite yet! There are a few things you should know before powering the system on and using it.

## System Calibration

- On the first boot of the system, it will automatically go into calibration mode. This first calibration is mandatory and required for the system to pass its self-test on any boot.
  - To prepare for this calibration, you should first power on your transmitter, and ensure all of your flight control inputs (aileron, elevator, and rudder) are centered and that your mode switch is set to the bottom-most/off position.
    - **Please double-check this step!!** Whatever state your controls are in now is what the system will assume is neutral deflection on the flight controls; issues can result from an improper calibration on this step.
  - Once you have confirmed all controls are in these positions, you may power the system by plugging in your battery. The Pico's status LED should illuminate, and all connected servos should move a small amount to self-test.
  - After a few seconds, the Pico's LED should begin flashing rapidly, which indicates calibration is underway. The calibration should take about 4-5 minutes. Do **NOT** touch the transmitter at this time! If you do happen to, power off the system immediately as this can cause problems later on.
  - After this time has elapsed, you should observe the LED become steady again. This means the system has completed the calibration successfully. If the LED is still flashing, please refer to our [error codes guide](https://github.com/MylesAndMore/pico-fbw/wiki/Error-Codes) to troubleshoot the problem.
  - Great job! You're done with the most challenging parts. Continue reading to learn about the other calibration you must complete before flying.

## IMU Calibration

- If you are using the BNO055 IMU unit, it requires its own calibration. 
  - The first step of calibration is to leave the sensor still and level, which should have already been satisfied during the previous calibration.
  - The next step is to move the sensor (and therefore your aircraft) in a figure eight pattern a few times to complete calibration (of the compass). Your IMU should be ready to go once you have completed this process!

## PID Calibration

- The system uses a PID system to operate the flight controls in all modes except direct, so a properly tuned system is required for good function. Each aircraft behaves differently, so you must complete this tuning for your case. This is covered in [another page](https://github.com/MylesAndMore/pico-fbw/wiki/PID-Tuning), but I recommend reading up on [how to operate the system](https://github.com/MylesAndMore/pico-fbw/wiki/How-To-Use-the-System) before attempting that.
