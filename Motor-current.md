[trinamic.com - chopper modes](https://www.trinamic.com/technology/motor-control-technology/chopper-modes)

[trinamic.com - microstepping](https://www.trinamic.com/technology/motor-control-technology/microstepping)


# 1 Spreadcycle
SpreadCycle™ PWM Chopper is the basic chopper mode for the TMC2209
```
tmc.setCurrent(800)
tmc.setInterpolation(False)
tmc.setSpreadCycle(True)
tmc.setMicrosteppingResolution(2)
```
<img width="403" alt="TMC2209_osci1" src="https://user-images.githubusercontent.com/8201379/165305692-b8bfdf4a-3622-4130-a1ee-59e4516e1f93.png">

# 2 Stealthchop
StealthChop™ Voltage Chopper is a more advanced chopper mode on the TMC2209. It is more quiet than the SpreadCycle mode, but less capable for high dynamics and high speeds.
```
tmc.setCurrent(800)
tmc.setInterpolation(False)
tmc.setSpreadCycle(False)
tmc.setMicrosteppingResolution(2)
```

<img width="403" alt="TMC2209_osci2" src="https://user-images.githubusercontent.com/8201379/165305697-08cc0666-fcc8-410d-aa19-64d92727c395.png">

# 3 Fullstepping
```
tmc.setCurrent(800)
tmc.setInterpolation(False)
tmc.setSpreadCycle(True)
tmc.setMicrosteppingResolution(1)
```

<img width="403" alt="TMC2209_osci5" src="https://user-images.githubusercontent.com/8201379/165580462-e703b39f-9c83-46b0-88c2-e7d6d1d4edc9.png">


# 4 Interpolation
The TMC2209 has the capability to interpolate the steps from the Raspberry Pi up to 256 microstepping. The Raspberry Pi with Python is not fast enough for native 256 microsteppingwith reasonable speeds, so this is a good possibility to get much smoother motor movement.
```
tmc.setCurrent(800)
tmc.setInterpolation(True)
tmc.setSpreadCycle(True)
tmc.setMicrosteppingResolution(2)
```

<img width="403" alt="TMC2209_osci3" src="https://user-images.githubusercontent.com/8201379/165305702-10c86546-5cff-4376-ac42-c8a600860506.png">

# 5 low current
```
tmc.setCurrent(200)
tmc.setInterpolation(False)
tmc.setSpreadCycle(True)
tmc.setMicrosteppingResolution(2)
```

<img width="403" alt="TMC2209_osci4" src="https://user-images.githubusercontent.com/8201379/165305705-ae5fa8b3-20b7-415f-8305-70001638a901.png">

