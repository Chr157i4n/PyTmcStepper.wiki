[trinamic.com - chopper modes](https://www.trinamic.com/technology/motor-control-technology/chopper-modes)

[trinamic.com - microstepping](https://www.trinamic.com/technology/motor-control-technology/microstepping)

In the following oscilloscope diagrams the yellow signal is the step signale. Every pulse moves the motor one microstep. The blue curve is the motor current from one of the motor coils. The current in the other coil looks the same, but has a phase shift.

# 1 Spreadcycle
SpreadCycle™ PWM Chopper is the basic chopper mode for the TMC2209
```python
tmc.set_current(800)
tmc.set_interpolation(False)
tmc.set_spreadcycle(True)
tmc.set_mcrostepping_resolution(2)
```
<img width="403" alt="TMC2209_osci1" src="https://user-images.githubusercontent.com/8201379/165305692-b8bfdf4a-3622-4130-a1ee-59e4516e1f93.png">

# 2 Stealthchop
StealthChop™ Voltage Chopper is a more advanced chopper mode on the TMC2209. It is more quiet than the SpreadCycle mode, but less capable for high dynamics and high speeds. If the load on the motor is not too high this is the chopper mode, that should be used.
```python
tmc.set_current(800)
tmc.set_interpolation(False)
tmc.set_spreadcycle(False)
tmc.set_mcrostepping_resolution(2)
```

<img width="403" alt="TMC2209_osci2" src="https://user-images.githubusercontent.com/8201379/165305697-08cc0666-fcc8-410d-aa19-64d92727c395.png">

# 3 Fullstepping
In Fullstepping only a sequence of 4 different polarities of both motor coils is beeing used. When using microstepping the motor coils there are more steps in between in which the coils are partially energized.
With microstepping the movement gets smoother, but some torque will be lost.
```python
tmc.set_current(800)
tmc.set_interpolation(False)
tmc.set_spreadcycle(True)
tmc.set_mcrostepping_resolution(1)
```

<img width="403" alt="TMC2209_osci5" src="https://user-images.githubusercontent.com/8201379/165580462-e703b39f-9c83-46b0-88c2-e7d6d1d4edc9.png">


# 4 Interpolation
The TMC2209 has the capability to interpolate the steps from the Raspberry Pi up to 256 microstepping. The Raspberry Pi with Python is not fast enough for native 256 microstepping with reasonable speeds, so this is a good possibility to get much smoother motor movement.
```python
tmc.set_current(800)
tmc.set_interpolation(True)
tmc.set_spreadcycle(True)
tmc.set_mcrostepping_resolution(2)
```

<img width="403" alt="TMC2209_osci3" src="https://user-images.githubusercontent.com/8201379/165305702-10c86546-5cff-4376-ac42-c8a600860506.png">

# 5 low current
```python
tmc.set_current(200)
tmc.set_interpolation(False)
tmc.set_spreadcycle(True)
tmc.set_mcrostepping_resolution(2)
```

<img width="403" alt="TMC2209_osci4" src="https://user-images.githubusercontent.com/8201379/165305705-ae5fa8b3-20b7-415f-8305-70001638a901.png">

