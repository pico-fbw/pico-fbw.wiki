pico-fbw outputs a complete debug log over serial for troubleshooting and debug use.

The log is partially enabled by default and can be accessed over both USB and UART (baudrate 115200).
Most users will opt to use USB. Simply connect a data-capable USB cable to a device with a serial monitor.
You can find a serial monitor available on most platforms, even in the browser. Google is your friend here!

Once you've set up your serial monitor and connected/powered on pico-fbw, a serial port should have appeared.
You can verify this is pico-fbw by typing `ABOUT` into the console. If you've set everything up correctly, you should see information about pico-fbw!

If you'd like to use UART, more information about that can be found on the [API page](https://github.com/pico-fbw/pico-fbw/wiki/API).

### Using the debug log

pico-fbw's error codes can be quite broad at times, but most of the time the debug log has more specific information about any problems encountered.

Simply try to reproduce your problem. For example, if there's an error occuring during bootup, turn pico-fbw on while the log is open.

### Additional info

Much of the debug log is disabled by default, and can be enabled in the [Config Editor](https://github.com/pico-fbw/pico-fbw/wiki/Config).
More specific info pertaining to subsystems (AAHRS, GPS, etc.) can be obtained through editing the config.
