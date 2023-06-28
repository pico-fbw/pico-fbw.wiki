Here is some quick information on how to use the system before you take your first flight.

### Mode switch
- This is the heart of the system! It controls the current mode of the system.
- The system will attempt to enter whichever mode is currently selected, and if this mode is not safely achievable, the system will automatically degrade itself into lower and lower modes.
- The lowest position always corresponds to direct mode.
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
