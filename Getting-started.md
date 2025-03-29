## Installation
### Installation with PIP
```shell
pip3 install PyTmcStepper
```
### Installation with GIT
clone this repo to your Raspberry Pi using  
```shell
git clone https://github.com/Chr157i4n/PyTmcStepper
```

### Serial Port
If you use the Raspberry Pi OS you can enable the serial port in  
```shell
sudo raspi-config
```
<img src="https://github.com/Chr157i4n/TMC2209_Raspberry_Pi/assets/8201379/4284685a-5cbc-4e89-a947-5cc623f30d25" alt="raspi-config" width="50%"/>

make sure that you disable the login shell over serial

```
Would you like a login shell to be accessible over serial?  --> No
Would you like the serial port hardware to be enabled? --> Yes
```
For other OS, you must check yourself how to activate the serial interface.

In Order to gain access to the serial port on the Raspberry Pi OS, you must add your user to the dialout group:
```shell
sudo usermod -a -G dialout <your-user>
```

You can check the permission on your serial port with
```shell
ls -lha /dev/serial0
```
This should show a symbolic link to your actual serial port `/dev/serial0 -> ttyS0`
```shell
ls -lha /dev/ttyS0
```
![grafik](https://github.com/Chr157i4n/TMC2209_Raspberry_Pi/assets/8201379/85e0be72-0b85-4fcd-a3a6-eb1339f1af9e)

It should show, that the dialout group has read/write access to the file. Otherwise you need to change the permissions on that file with `chmod`.

### Board Support

The following table shows the supported boards and which libraries for GPIO access is beeing used for that board.

Library     | Installation Parameter    | Boards
----------- | ------------------------- | -----------
RPi.GPIO    | RASPBERRY_PI              | Pi4, Pi3 etc.
gpiozero    | RASPBERRY_PI5             | Pi5
Jetson.GPIO | NVIDIA_JETSON             | Nvidia Jetson
pheriphery  | LUCKFOX_PICO              | Luckfox Pico
OPi.GPIO    | ORANGE_PI                 | Orange Pi

Those libraries are needed for this library to work. You can either install the correct library yourself.
You can also install the needed GPIO library by specifing the Installation Parameter while installing this library:

```shell
pip3 install PyTmcStepper[RASPBERRY_PI]
```

## Driver Support

The currently supported drivers are:

Driver  | Interface
--      | --
TMC2208 | UART
TMC2209 | UART
TMC2240 | SPI/UART

## Submodules

with V0.7 the code for enabling the motor current output and the code for controling the motion of the drivers
is split into their own classes to be able to support the diverse methods.

### EnableControl

The EnableControl module controls the motor current output. It has a function `set_motor_enabled` with one boolean parameter. This function is used to enable or disable the Motor current output.

EnableControl   | Class                 | Driver    | Notes
--              | --                    | --        | --
Pin             | [TmcEnableControlPin](src/tmc_driver/enable_control/_tmc_ec_pin.py)   | all       | the EN Pin of the Driver needs to be connected to a GPIO of the Pi
TOff            | [TmcEnableControlToff](src/tmc_driver/enable_control/_tmc_ec_toff.py)  | all       | the EN Pin needs to be connected to GND.<br />On the TMC2209 this enables current Output on Startup!<br />On the TMC2240 this works fine, because TOff is per default 0 (off).

### MotionControl

The MotionControl module controls the motion of the motor. Before a movement the motor current output needs to be enabled by the [EnableControl](#enablecontrol) module.

MotionControl   | Class                     | Driver    | Notes
--              | --                        | --        | --
STEP/DIR        | [TmcMotionControlStepDir](src/tmc_driver/motion_control/_tmc_mc_step_dir.py)  | all       | the STEP and DIR pin of the driver must each be connected to a GPIO of the Pi
STEP/REG        | [TmcMotionControlStepReg](src/tmc_driver/motion_control/_tmc_mc_step_reg.py)   | all       | only the STEP pin needs to be connected to a GPIO of the Pi.<br />The direction is controlled via the Register.
VACTUAL         | [TmcMotionControlVActual](src/tmc_driver/motion_control/_tmc_mc_vactual.py)  | TMC220x   | the Direction and Speed is controlled via Register. But VActual does only allow setting a speed and therefore cannot control positioning of the Motor.
STEP_PWM/DIR    | [TmcMotionControlStepPwmDir](src/tmc_driver/motion_control/_tmc_mc_step_pwm_dir.py) | all | In contrast to STEP/DIR, the step pin is controlled by PWM. This reduces the load on the CPU, but does not allow precise positioning (similar to the VACTUAL).<br />STEP must be connected to a PWM-capable pin for this purpose

Further methods of controlling the motion of a motor could be:

- using the built in Motion Controller of the TMC5130
- via a µC which controlls the Motor
- highperformance Step/Dir Library written in a compiled language (C/C++)

### Com

Com     | Class         | Driver    | Notes
--      | --            | --        | --
UART    | [TmcComUart](src/tmc_driver/com/_tmc_com_uart.py)    | all       | Communication via UART (RX, TX). See [Wiring](#uart)<br />[pyserial](https://pypi.org/project/pyserial) needs to be installed
SPI     | [TmcComSpi](src/tmc_driver/com/_tmc_com_spi.py)     | TMC2240   | Communication via SPI (MOSI, MISO, CLK, CS). See [Wiring](#spi)<br />[spidev](https://pypi.org/project/spidev) needs to be installed

## Wiring

![wiring diagram](docs/images/wiring_diagram.png)

Pin TMC | Color     | connect to                    | Function
--      | --        | --                            | --
VDD     |           | 3,3V of Raspberry Pi          | recommended, for forcing the TMC to use 3,3V logic level
GND     | BLACK     | GND of Raspberry Pi           | GND for VDD and Signals
VM      | RED       | 12V or 24V of power supply    | power for the motor
GND     | BLACK     | GND of power supply           | power for the motor
EN      | RED       | GPIO21 of Raspberry Pi        | enable the motor output
STEP    | GREEN     | GPIO16 of Raspberry Pi        | moves the motor one step per pulse
DIR     | WHITE     | GPIO20 of Raspberry Pi        | set the direction of the motor
DIAG    | ORANGE    | GPIO26 of Raspberry Pi        | optional, for StallGuard

The GPIO pins can be specific when initiating the class.
If you test this on a breadboard, make sure to cut off the bottomside of the pins (Vref and DIAG) next to the EN pin, so that they are not shorted trough the breadboard.

### UART

Pin TMC                     | Color     | connect to            | Function
--                          | --        | --                    | --
TX or PDN_UART with 1kOhm   | YELLOW    | TX of Raspberry Pi    | send data to TMC via UART
RX or PDN_UART directly     | YELLOW    | RX of Raspberry Pi    | receive data from TMC via UART

### SPI

Pin TMC | Color | connect to                        | Function
--      | --    | --                                | --
MOSI    |       | MOSI                              | Data from Pi to TMC
MISO    |       | MOSI                              | Data from TMC to Pi
SPI-CLK |       | CLK                               | Clock for SPI
CS      |       | SPI CE0 (for the demo scripts)    | Chipselect (2nd parameter of TmcComSpi "spi_dev")

## Demo scripts

You can run the demo scripts files from the main directory with

```shell
python3 -m demo.demo_script_01_uart_connection
```

### [demo_script_01_uart_connection.py](demo/demo_script_01_uart_connection.py)

This only communicates with the TMC driver over UART. It should set some settings in the driver and then outputs the settings.
When it outputs ```TMC2209: UART Communication Error```, you need to check the UART-connection.

### [demo_script_02_pin_connection.py](demo/demo_script_02_pin_connection.py)

This script enables the raspberry GPIO output for the dir, en and step pin and then checks the TMC driver register,
whether the driver sees them as HIGH or LOW. Because the enabled pin is activated for a short time, the motor current ouput
will be also activated in this script for a short time.
This script should output:
Pin DIR:        OK
Pin STEP:       OK
Pin EN:         OK
if not, check the connection of the pin.

### [demo_script_03_basic_movement.py](demo/demo_script_03_basic_movement.py)

This script shows the different functions available to move the motors.
The motor is moved 4 times one revolution back and forth.

### [demo_script_04_stallguard.py](demo/demo_script_04_stallguard.py)

In this script the stallguard feature of the TMC2209 is being setup.
A funtion will be called, if the driver detects a stall. The function stops the current movement.
The motor will be moved 10 revolutions. If the movement is finished unhindered, the script outputs ```Movement finished successfully```.
If you block the motor with pliers or something similar, the the motor will stop and the script outputs ```StallGuard!``` and ```Movement was not completed```

### [demo_script_05_vactual.py](demo/demo_script_05_vactual.py)

VACTUAL enables the motor to be moved via the COM interface (UART) without additional GPIOs. The motor speed is transmitted as a value in +-(2^23)-1 [µsteps / t] via the COM interface.

### [demo_script_06_multiple_drivers.py](demo/demo_script_06_multiple_drivers.py)

Multiple drivers can be addressed via UART by setting different addresses with the MS1 and MS2 pins.
Simultaneous movement of multiple motors can be done with threaded movement.
When using SPI different Drivers are accessed via the Chip Select pin.

### [demo_script_07_threads.py](demo/demo_script_07_threads.py)

In this script, the movement of a stepper with threads is shown. This can be used to do other task while moving a motor, or to move several motors simultaneous.

### [demo_script_08_log_to_file.py](demo/demo_script_08_log_to_file.py)

This script shows how you can alter the formatting of the TMC2209 log messages and redirect the log output to a file called `tmc2209_log_file.log` that will be created in the current directory.

\
\
For me these baudrates worked fine: 19200, 38400, 57600, 115200, 230400, 460800, 576000.

If the TMC2209 driver is connected to the Vmotor, the internal voltage regulator will create the Vio for the chip.
So you don't need to connect anything to the Vio pin of the driver.

## Usage

The library currently uses functions to access the TMC registers, but Python properties for internal getters/setters.

```python
from tmc_driver.tmc_2209 import *
tmc = Tmc2209(TmcEnableControlPin(21), TmcMotionControlStepDir(16, 20), TmcComUart("/dev/serial0"))

tmc.set_direction_reg(False)
tmc.set_current(300)
tmc.set_interpolation(True)
tmc.set_spreadcycle(False)
tmc.set_microstepping_resolution(2)
tmc.set_internal_rsense(False)

tmc.acceleration_fullstep = 1000
tmc.max_speed_fullstep = 250

tmc.set_motor_enabled(True)

tmc.run_to_position_steps(400)
tmc.run_to_position_steps(0)

tmc.set_motor_enabled(False)
```

![wiring photo](https://github.com/Chr157i4n/TMC2209_Raspberry_Pi/blob/main/docs/images/wiring_photo.jpg)
