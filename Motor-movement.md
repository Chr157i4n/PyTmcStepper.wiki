The TMC2209 stepper driver has to possibilites to drive the motor. Either trough the STEP/DIR pins or the UART Interface and the VACTUAL register.
For both methods, the EN pins needs to be used to enable the motor current output.

# STEP/DIR
The normal way to drive a stepper with a stepper driver, which all stepper driver boards support, is the STEP/DIR interface. After enabling the motor current output with the EN pin. The STEP pin can be used to move the motor. Each time a pulse is send to the driver on the STEP pin, the motor moves one step (one µstep). With the DIR pin the direction of this movement can be inverted.

In order to get to high velocities, an acceleration is needed.
The code for getting a speed profile for stepper motor is from the AccelStepper library:
https://www.airspayce.com/mikem/arduino/AccelStepper/

Which is based on the theory "Generate stepper-motor speed profiles in real time" by David Austin:
https://www.embedded.com/generate-stepper-motor-speed-profiles-in-real-time

Basicly the time for each step is calulacted new after each step.

According to the TMC2209 datasheet from trinamic the miniumum pulse time for the STEP signal is 100ns. Therefore the STEP pins is beeing pulsed fo 1000ns in the makeAStep function.
This image shows the STEP pin signal. each pulse is 1µs long and the distance between the signals is antiproportional to the motor speed. The image shows an deccerlation of a stepper motor.

<img width="403" alt="TMC2209_osci_deccel" src="https://user-images.githubusercontent.com/8201379/165303995-429f402b-382a-4755-b4b7-10ca5ae6c5d4.png">


# UART/VACTUAL
