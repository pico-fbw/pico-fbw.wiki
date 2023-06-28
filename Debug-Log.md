pico-fbw outputs a complete debug log over serial for troubleshooting and debug use.

By default, if you connect a USB cable to a computer and initialize a serial monitor (115200 baud), you can see a watered-down version of this log, easy as that!
But there's more customization to be had (as always), read on if you're interested.

In the root ```CMakeLists.txt``` file, you can customize where the debug log goes. You will see two lines that look like this:
```cmake
pico_enable_stdio_usb(${PROJECT_NAME} 1)
pico_enable_stdio_uart(${PROJECT_NAME} 0)
```

USB debugging is enabled by default. If you wish to disable all debugging you can set both these options to 0, set both to 1, or enable just one. The system will automatically output the log to whatever outputs are enabled.
- Note that if both options are set to 0 then all debug support including USB/UART libraries and all debug code lines are left out of the build which may offer a negligible performance increase if you are looking for one.

***

You can also further customize what messages are outputted to the debug log in ```config.h```. Towards the bottom of the file there is a _debug_ section where you can enable more debug features, including Wi-Fly's debug log and its internal communications systems.

For example, to enable Wi-Fly debugging and data dumping, you would change these lines:
```c
#define WIFLY_DEBUG_printf     // printf
#define WIFLY_DUMP_DATA     0  // 1
```
to this:
```c
#define WIFLY_DEBUG_printf  printf
#define WIFLY_DUMP_DATA     1
```
and so forth for other options.

Enjoy!
