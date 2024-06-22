**Brief:** Reads the value of one config value, or optionally the entire config.

**Input:** `{"section":"","key":""}`
    - *section*: name of the section that the desired key is located in
    - *key*: name of the key of which the value is desired

**Returns:** `{"sections":[{"name":"","values":[number|""]}]}`
    - Returned values are split into their respective sections.
    - *sections*: an array of sections, which contain values. Only the sections which are relavent to the current request are included.
        - *name*: the name of the section
        - *values*: an array of values. Only the values relavent to the current request are included. A single value can be either a number or a string. Values will appear in their respective config order.

**Notes:** Check out the [config docs](https://github.com/pico-fbw/pico-fbw/wiki/Config) for more in-depth information on the config itself before attempting to use this command.
