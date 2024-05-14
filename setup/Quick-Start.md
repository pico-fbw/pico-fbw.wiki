Here is some quick information on how to use the system before you take your first flight.

### Mode switch

- The system will enter whichever mode is currently selected.
If the user moves the switch to a different position, the system will then attempt to engage that mode.
- The system itself is also able to automatically change modes. For example, it can enter holding mode after auto mode is complete,
or enter direct mode if there is a problem with a sensor.
  - Moving the mode switch to a new position will always enter that mode no matter what the system has commanded
  (unless that mode is unachievable, such as in the case of a sensor fault).
  The user always has the last word!
- **Positions:** The lowest position always corresponds to direct mode.
- _If you are using a two-position switch:_
  - The highest position corresponds to normal mode if no flightplan is present, and auto mode if a flightplan is present.
- _If you are using a three-position switch:_
  - The middle position corresponds to normal mode.
  - The highest position corresponds to auto mode.

### Direct mode

- The system will enter this mode automatically if it feels something is critically wrong, or if the user selects it.
- User inputs are transmitted directly to the flight controls.
- If the system forcefully enters direct mode the user cannot enter a different mode until the issue has been fixed or the system has been rebooted.

### Normal mode

- The system will attempt to hold the user's inputs.
- This mode must be entered through the mode switch.
- Operates similarly to an Airbus fly-by-wire system.

### Auto mode

- The system will attempt to fly a preprogammed flightplan.
- This mode must be entered through the mode switch, and can only be entered once a flightplan has been uploaded.
- Offers lateral, vertical, and speed guidance to the aircraft.

Great! At this point, you've completed your base setup and training to become a professional pico-fbw pilot!
Feel free to take to the skies to test out your new setup, I'm sure you're super excited by now!
Just make sure to continue onto to the [next steps](https://github.com/pico-fbw/pico-fbw/wiki/Next-Steps) eventually.

If the weather isn't looking too great today, you'd like some tips, or you just want to learn a bit more about what pico-fbw is capable of,
you can branch out to the [next steps](https://github.com/pico-fbw/pico-fbw/wiki/Next-Steps).
