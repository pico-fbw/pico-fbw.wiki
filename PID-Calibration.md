This page goes over how to calibrate your PID system.

You have two options, automatic and manual calibration.

## Automatic
- **Disclaimer!** Currently, automatic tuning is still a beta feature! I tested it myself but your results may vary. It's possible the auto tuning will simply fail, and it has the possibility to cause damages if you aren't careful. If you proceed, keep the safety of you, others, and your aircraft in mind at all times, and please notify me of your findings!
- Automatic tuning works by making small inputs on the flight controls and using the IMU to observe the aircraft's response. This can give a quite accurate picture to the system of how your aircraft flies, and can be applied to future scenarios to provide a realistic fly-by-wire experience.
- To activate automatic tuning:
  - Take off and navigate your aircraft (in direct mode) into an area free of obstructions, and gain some altitude to recover in a worst-case scenario.
  - Flip your mode switch to the uppermost position. If automatic tuning has not been completed yet, the system will automatically begin tuning. Make sure to keep watchful eyes on your aircraft **at all times** and be ready to take control if needed.
  - The system will abandon automatic tuning if it senses manual inputs on the controls or if the mode switch is returned to direct.
  - You'll know tuning is complete when the system ceases making inputs on the controls.
  - At this point, I would recommend bringing the aircraft down to ensure there are no error codes (the LED should be steady). If this is the case, tuning is complete and these values have been saved to your device, so you shouldn't have to tune again unless you change your aircraft!

## Manual
- tbd

## Resetting Tunings
- tbd
