**Brief:** Retrieves any logs that have been generated since pico-fbw was powered on.

**Input:** None.

**Returns:** `{"logs":[{"type":number,"msg":"","code":number,"timestamp":number}]}`
    - *logs*: an array of logs
        - *type*: the type of the log, otherwise known as its severity
          - 1: info; something decently unimportant happened
          - 2: warning; something out of the ordinary happened, but it wasn't too severe
          - 3: error; something went very wrong
          - 4: fatal; halts pico-fbw
        - *msg*: a short log message
        - *code*: the log's code (FBW-__)
            - Could possibly be -1 if no code is applicable.
        - *timestamp*: the time at which the log was generated
            - This timestamp is the number of microseconds since pico-fbw was powered on.

**Notes:** See the [error code guide](https://github.com/pico-fbw/pico-fbw/wiki/Error-Codes) for more information on FBW codes.
