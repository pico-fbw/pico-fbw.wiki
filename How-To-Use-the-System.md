Here is some quick information on how to use the system before you take your first flight.

### Mode switch
- On startup, the system will enter whichever mode is currently selected. If the user moves the switch to a different position, the system will then attempt to engage that mode.
- The system itself is also able to automatically change modes. For example, it can enter holding mode after auto mode is complete, or enter direct mode if there is a problem with a sensor.
  - Moving the mode switch to a new position will always enter that mode no matter what the system has commanded. The user always has the last word!
  - The only exception is if there is a failure, and there the system will prevent entering all modes other than direct, but this is unlikely.
- **Positions:** The lowest position always corresponds to direct mode.
- _If you are using a two-position switch:_
  - The highest position corresponds to normal mode.
- _If you are using a three-position switch:_
  - The middle position corresponds to normal mode.
  - The highest position is not yet implemented.

### Direct mode
- The system will enter this mode automatically if it feels something is critically wrong, or if the user selects it.
- User inputs are transmitted directly to the flight controls.
- If the system forcefully enters direct mode the user cannot enter a different mode until the issue has been fixed or the system has been rebooted.

### Normal mode
- The system will attempt to hold the user's inputs.
- This mode must be entered through the mode switch.
- Operates similarly to an Airbus fly-by-wire system.

Great! Now that you understand how the system works, it's time to move on to [some more tuning](https://github.com/MylesAndMore/pico-fbw/wiki/PID-Tuning).
