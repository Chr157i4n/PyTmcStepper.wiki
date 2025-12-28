# Single Board Computer (Raspberry Pi)

- Raspberry Pi
- Nvidia Jetson
- Luckfox Pico
- Orange Pi
The lib detects the Board based on the content of /proc/device-tree/model automatically.
If you want your board supported, you need to find a gpio library that works on your board (RPi.GPIO, gpiozero etc) and write a wrapper for it. Then it needs to be added to this [board_mapping](https://github.com/Chr157i4n/PyTmcStepper/blob/480b31fdd42ef22a0c26c04a9bda39294bc4eb77/src/tmc_driver/tmc_gpio/__init__.py#L37-L59)

Just clone the Repository directly on the board and run a demo script on it.



# Windows (FT232H)
With the lib [PyFtdi](https://eblot.github.io/pyftdi) this lib can be used to control a TMC driver via USB and a FT232H.
One Limitation of this is, that the FT232H does not support interrupts and therefore StallGuard via interrupt pin can't be used.

# Micropython
With version 0.9 changes were made to support Micropython. Micropython does not have all lib builtin that the normal CPython has. Some of those dependencies were removed, but some are still needed. Some of the minimal implementation as replacements for Micropython are available through [mip](https://docs.micropython.org/en/latest/reference/packages.html) (abc, threading, types). But [Enum ist still not supported](https://github.com/micropython/micropython-lib/pull/980).
All external modules needed for Micropython are currently in the [repository subfolder](https://github.com/Chr157i4n/PyTmcStepper/tree/main/micropython/lib).

## MicroPico
The VScode Addon MicroPico is being used to upload the lib to the Micropython Controller:

https://github.com/paulober/MicroPico

https://marketplace.visualstudio.com/items?itemName=paulober.pico-w-go

Before running a demo script, the lib and all external libs need to be uploaded to the board

<img width="475" height="104" alt="grafik" src="https://github.com/user-attachments/assets/bbdf738d-89a7-4d51-8a41-0e7451ce6e7b" />
<img width="881" height="147" alt="grafik" src="https://github.com/user-attachments/assets/2cf709ca-2725-45e5-8a9f-7ae04808170f" />
<img width="912" height="174" alt="grafik" src="https://github.com/user-attachments/assets/10134d0e-7bfa-4e97-b05d-e917972f703a" />

Both the content of the src folder and the external libs in the micropython folder needs to be uploaded to the controller.

Afterward a demo script can be run with the Run button on the status bar

<img width="481" height="100" alt="grafik" src="https://github.com/user-attachments/assets/127a556a-859d-474a-8e7b-8481de8a7d7f" />

