pico-fbw comes with a built-in API that allows access to flight parameters and control over the aircraft externally.

### How to access the API

The API can be accessed in two ways--over UART and over USB (if your device supports it).
It will automatically become accessible after the boot process is complete, if enabled.

The API can be enabled/disabled in the [config](https://github.com/pico-fbw/pico-fbw/wiki/Config). It is enabled by default.

- **UART**
  - This method may be preferred as a cleaner/more embedded solution, but it is a bit more difficult.
  - To utilize UART, your device must support UART communication.
  Many embedded and IoT devices, such as the Raspberry Pi or Arduino (and their numerous clones) usually do.
  - Identify which pin on your device corresponds to RX, and which one corresponds to TX.
    - **RX**: Connect to **GP12** on the Pico
    - **TX**: Connect to **GP13** on the Pico
  - Now, access the UART interface (baudrate 115200) and you're in!
- **USB**
  - Simply connect another device to the Pico's micro-USB port with a data-capable USB cable.
    - This will open a serial port on that device, which can be used to access the API.
    - Connect to the serial port and you're in!
    - Many guides can be found online for how to access serial ports on all major operating systems.

Additionally, there are many libraries for languages like Python to send and recieve messages over USB/UART,
so you can create programs that interact with pico-fbw over its API. As an example, the Config Editor on this site actually uses the API!

### How to use the API

The API utilizes JSON for input and output, so a base understanding of this data format is necessary.
It contains many commands, which can be broken up into four main sections: **GET**, **SET**, **TEST**, and **MISC**.

- **GET** commands obtain information from pico-fbw, such as sensor data, control inputs, config values, and more.
- **SET** commands command pico-fbw to execute actions, such as changing modes, thrust, and moving the aircraft.
- **TEST** commands can test the different subsystems of pico-fbw while on the ground.
- **MISC** commands don't fall into any other category. Some act more like **GET** commands and some more like **SET** commands.

Additionally, the API utilizes a return code system similar to HTTP. The possible return codes include:

- _200 OK_: Request successful. All good!
- _202 Accepted_: Request sucessful, but isn't complete yet.
- _204 No Content_: Request successful, but no content available to return.
- _400 Bad Request_: Invalid request format or parameters.
- _403 Forbidden_: The request is not allowed in the current state.
- _404 Unknown Command_: The requested command does not exist.
- _409 Conflict_: The request cannot be completed due to a conflict with the current state.
- _500 Internal Error_: An internal error occured executing the requested command.
  If this happens, try turning on the debug log to see what may be going wrong,
  and [open an issue](https://github.com/pico-fbw/pico-fbw/issues/new/choose) if necessary.
- _-_: If a GET command succeeds, it will return no code, only the information that it fetched.
  Additionally, all MISC commands do not return codes, as they are meant to be manually utilized.

Here is a list of all commands, a short description of their function, their arguments, and return values.
We can't wait to see what you create!

- **GET**
  - [GET_CONFIG](https://github.com/pico-fbw/pico-fbw/wiki/GET_CONFIG) - _Get system configuration value(s)_
  - [GET_FLIGHTPLAN](https://github.com/pico-fbw/pico-fbw/wiki/GET_FLIGHTPLAN) - _Get raw flightplan data_
  - [GET_INFO](https://github.com/pico-fbw/pico-fbw/wiki/GET_INFO) - _Get system information_
  - [GET_INPUT](https://github.com/pico-fbw/pico-fbw/wiki/GET_INPUT) - _Get current control inputs_
  - [GET_LOGS](https://github.com/pico-fbw/pico-fbw/wiki/GET_LOGS) - _Get system logs_
  - [GET_MODE](https://github.com/pico-fbw/pico-fbw/wiki/GET_MODE) - _Get the current flight mode_
  - [GET_SENSOR](https://github.com/pico-fbw/pico-fbw/wiki/GET_SENSOR) - _Get sensor data_

- **SET**
  - [SET_BAY](https://github.com/pico-fbw/pico-fbw/wiki/SET_BAY) - _Set the current position of the drop bay_
  - [SET_CONFIG](https://github.com/pico-fbw/pico-fbw/wiki/SET_CONFIG) - _Set system configuration value(s)_
  - [SET_FLIGHTPLAN](https://github.com/pico-fbw/pico-fbw/wiki/SET_FLIGHTPLAN) - _Set raw flightplan data_
  - [SET_MODE](https://github.com/pico-fbw/pico-fbw/wiki/SET_MODE) - _Set the current flight mode_
  - [SET_TARGET](https://github.com/pico-fbw/pico-fbw/wiki/SET_TARGET) - _Set the desired attitude/thrust target_
  - [SET_WAYPOINT](https://github.com/pico-fbw/pico-fbw/wiki/SET_WAYPOINT) - _Create and track onto a Waypoint_

- **TEST**
  - [TEST_ALL](https://github.com/pico-fbw/pico-fbw/wiki/TEST_ALL) - _Runs all possible system tests using default values_
  - [TEST_AAHRS](https://github.com/pico-fbw/pico-fbw/wiki/TEST_AAHRS) - _Tests the AAHRS_
  - [TEST_GPS](https://github.com/pico-fbw/pico-fbw/wiki/TEST_GPS) - _Tests the GPS module_
  - [TEST_PWM](https://github.com/pico-fbw/pico-fbw/wiki/TEST_PWM) - _Tests the PWM input system_
  - [TEST_SERVO](https://github.com/pico-fbw/pico-fbw/wiki/TEST_SERVO) - _Tests the servo(s)_
  - [TEST_THROTTLE](https://github.com/pico-fbw/pico-fbw/wiki/TEST_THROTTLE) - _Tests the throttle_

- **MISC**
  - [ABOUT](https://github.com/pico-fbw/pico-fbw/wiki/ABOUT) - _Display system information_
  - [HELP](https://github.com/pico-fbw/pico-fbw/wiki/HELP) - _Display this help message_
  - [PING](https://github.com/pico-fbw/pico-fbw/wiki/PING) - _Pong!_
  - [REBOOT](https://github.com/pico-fbw/pico-fbw/wiki/REBOOT) - _Reboot the system_
  - [RESET](https://github.com/pico-fbw/pico-fbw/wiki/RESET) - _Reset pico-fbw to "factory" defaults_

### Notes

The serial interface is also used for the [debug log](https://github.com/pico-fbw/pico-fbw/wiki/Debug-Log).
It's possible for debug information to be sent to serial while a command is in progress, which may be undesirable for some applications.

The debug log can be disabled in the [Config Editor](https://github.com/pico-fbw/pico-fbw/wiki/Config).
In the `System` section, simply set all options labeled `Debug:` to `Disabled`.

Additionally, if you ever think something is broken or missing from the API, let us know by
[opening an issue](https://github.com/pico-fbw/pico-fbw/issues/new/choose)!
