**Brief:** Retrieves current user flight control inputs.

**Input:** None.

**Returns:** `{"ail":number,"ele":number,"rud":number,"thr":number,"switch":number}`
    - *ail*: the current position of the aileron input (0 - 180)
    - *ele*: the current position of the elevator input (0 - 180)
    - *rud*: the current position of the rudder input (0 - 180)
    - *thr*: the current position of the throttle input (0 - 100)
    - *switch*: the current position of the switch input (0 - 180)

**Notes:** Only the *ail* and *ele* fields are guaranteed to be present. The fields present depend on the configured control mode.
