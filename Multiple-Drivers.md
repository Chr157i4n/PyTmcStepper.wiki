# UART Communication
To be able to communicate with multiple drivers over UART there are several possibilities.
See in the datasheet 4.3 UART Signals on page 20 and 21.

## 1. Software Addressing (easiest)
<img width="600" alt="Software Addressing" src="https://github.com/Chr157i4n/TMC2209_Raspberry_Pi/assets/8201379/e137d37b-bccb-49bc-af73-0cbe543c2773">

For up to 4 drivers, addressing each one over one UART connecting can be used. With each UART Package an address is beeing send and only the correct TMC driver reacts and answers that package. The addressing of the drivers is beeing done by pulling the MS1_ADDR0 and MS2_ADDR1 pins to LOW or HIGH. Addressing the Drivers is already builtin the library by setting the driver_address when creating the TMC_2209 obbject.
See 
[test_script_06_multiple_drivers.py](https://github.com/Chr157i4n/TMC2209_Raspberry_Pi/blob/main/tests/test_script_06_multiple_drivers.py)


## 2. Analog Switches
<img width="600" alt="Analog Switches" src="https://github.com/Chr157i4n/TMC2209_Raspberry_Pi/assets/8201379/573f2c51-919c-468d-b921-c2bc8bac5667">

With analog switches more than 4 drivers can be addressed with UART

## 3. Only Write Access
<img width="600" alt="Only Write Access" src="https://github.com/Chr157i4n/TMC2209_Raspberry_Pi/assets/8201379/f2d09496-4929-44f1-8491-2a0a38418dc0">

You can connect all drivers with the same connection to the TX Pin of the Raspberry Pi, but the only write access is possible

# Moving multiple motors
## VACTUAL
by setting VACTUAL via UART all motors can be moved simultaneous without blocking the code and without using resources on the raspberry pi, but no accurate movement is possible with VACTUAL.

## STEP/DIR
You can move several motor with the STEP/DIR interface with velocity ramping via threads simultaneously.
see [test_script_07_threads.py](https://github.com/Chr157i4n/TMC2209_Raspberry_Pi/blob/main/tests/test_script_07_threads.py)

This function can be used to move a motor x steps in a thread:
```python
run_to_position_steps_threaded(steps)
```
To wait for a motor to finish its movement use this function
```python
wait_for_movement_finished_threaded()
```

you cann also use this function to stop the threaded movement immediatly:
```python
stop()
```