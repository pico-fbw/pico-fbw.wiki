**Brief:** Retrieves the requested sensor data from any active sensors.

**Input:** `{"data":"all|aahrs|gps|batt"}`
  - *data*: the type of sensor data that is desired
    - "all": provides data from all active sensors
    - "aahrs": provides data from the AAHRS (Altitude-Attitude Heading Reference System) such as orientation, movement rate, acceleration, and pressure data
    - "gps": provides data from the GPS, such as coordinates, estimated altitude, speed, and track data
    - "batt": provides data regarding the current battery (cell) voltages

**Returns:** `{"aahrs":{"roll":number|null,"pitch":number|null,"yaw":number|null,"roll_rate":number|null,"pitch_rate":number|null,"yaw_rate":number|null,"accel_x":number|null,"accel_y":number|null,"accel_z":number|null},"gps":{"lat":number|null,"lng":number|null,"alt":number|null,"speed":number|null,"track":number|null,"pdop":number|null,"hdop":number|null,"vdop":number|null,"sats":number|null},"batt":"batt":[number,...]}`
  - This output is for "data"="all". If a different "data" value is chosen, the output will include only the relavent data.
  - *aahrs*: contains AAHRS data
    - *roll*: the aircraft's current roll angle, in degrees (-180 - 180)
    - *pitch*: the aircraft's current pitch angle, in degrees (-180 - 180)
    - *yaw*: the aircraft's current yaw angle, in degrees (0 - 360)
    - *roll_rate*: the aircraft's current movement rate on the roll axis, in degrees per second
    - *pitch_rate*: the aircraft's current movement rate on the pitch axis, in degrees per second
    - *yaw_rate*: the aircraft's current movement rate on the yaw axis, in degrees per second
    - *accel_x*: the aircraft's current acceleration in the X direction, in *g*s
    - *accel_y*: the aircraft's current acceleration in the Y direction, in *g*s
    - *accel_z*: the aircraft's current acceleration in the Z direction, in *g*s
    - Note that the directions of acceleration are not clamped to the same directions as roll, pitch, and yaw, hence the use of X, Y, and Z instead.
  - *gps*: contains GPS data
    - *lat*: the aircraft's current latitude coordinate (-90 - 90)
    - *lng*: the aircraft's current longitude coordinate (-180 - 180)
    - *alt*: the aircraft's ESTIMATED current altitude, MSL, in ft
      - This altitude can be extremely inaccurate at times and as such is not recommended for navigational use. If this use case is required, a pressure-based source of altitude (such as a barometer) is recommended, and this source falls under AAHRS data.
    - *speed*: the aircraft's estimated current groundspeed, in kts
    - *track*: the aircraft's estimated current true track (NOT magnetic), in degrees (0 - 360)
    - *pdop*: the GPS's positional DOP (Dilution of Precision), a measure of GPS accuracy
    - *hdop*: the GPS's horizontal DOP
    - *vdop*: the GPS's vertical DOP
    - *sats*: the current number of satellites being tracked by the GPS
  - *batt*: contains battery data
    - Battery data is only supported on select platforms.
    - Each member of this array corresponds to one ADC pin/channel, in ascending order.
    - The amount of members varies by platform.

**Notes:** If, for whatever reason, the data from a sensor is deemed faulty or the sensor is inaccessible, the requested data will be returned as `null`.
