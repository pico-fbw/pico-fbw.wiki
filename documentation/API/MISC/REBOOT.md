**Brief:** Reboots pico-fbw.

**Input:** `{"bootloader":boolean}`

- *bootloader*: whether to reboot into this platform's bootloader mode

**Returns:** None.

**Notes:** Not all platforms support rebooting into the bootloader, in which case the *bootloader* parameter will be ignored.
