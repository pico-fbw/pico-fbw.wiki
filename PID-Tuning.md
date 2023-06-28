This page goes over how to tune your PID system.

You have two options, automatic and manual tuning.

## Automatic
- **Disclaimer!** Automatic tuning has the possibility to cause damage if you aren't careful. If you proceed, keep the safety of you, others, and your aircraft in mind at all times!
- Automatic tuning works by making small inputs on the flight controls and using the IMU to observe the aircraft's response. This can give a quite accurate picture to the system of how your aircraft flies and can be applied to future scenarios to provide a realistic fly-by-wire experience.
- To activate automatic tuning:
  - Take off and navigate your aircraft (in direct mode) into an area free of obstructions, and gain some altitude to recover in a worst-case scenario.
  - Flip your mode switch to the uppermost position. If automatic tuning has not been completed yet, the system will automatically begin tuning. Make sure to keep watchful eyes on your aircraft **at all times** and be ready to take control if needed.
  - The system will abandon automatic tuning if it senses manual inputs on the controls or if the mode switch is returned to direct.
  - You'll know tuning is complete when the system ceases making inputs on the controls.
  - At this point, I would recommend bringing the aircraft down to ensure there are no error codes (the LED should be steady). If this is the case, tuning is complete and these values have been saved to your device, so you shouldn't have to tune again unless...
  - ...you make any changes to your aircraft. If you, for example, change the weight and balance of your aircraft or move the Pico to another aircraft, you will have to complete all calibration once again.
    - The steps of how to accomplish this can be found [below](https://github.com/MylesAndMore/pico-fbw/wiki/PID-Tuning#resetting).

## Manual
- **Disclaimer!** This mode is only intended for advanced users who already know how a PID control loop works.
- The system's PID constants can be defined manually in the [configuration](https://github.com/MylesAndMore/pico-fbw/wiki/Configuring). If this is done, the system will skip automatic tuning and use those constants directly.
- Tune using trial and error. Set some constants, enter normal mode, test how they work, and adjust as needed. I have provided some starting values in the configuration values.
- Good luck!

## Resetting 
- This only applies to automatic tunings!
- If you want to reset your tunings, for example, if you are using a different aircraft, you can simply drop the reset program onto your Pico. It is available on [our releases page](https://github.com/MylesAndMore/pico-fbw/releases) (_pico-fbw-reset.uf2_). This program deletes all data written to the flash by the system, which includes PID tunings _as well as_ controls calibration data from earlier.
- This means that you must calibrate the controls again, as you did in your [first boot](https://github.com/MylesAndMore/pico-fbw/wiki/First-Boot-&-Calibration).
- Note that you may also want to run this reset program if you plan on using your Pico for another program. It is unlikely, but another program could possibly interpret pico-fbw's data as its own which could cause issues.
