The TMC2209 stepper driver uses one Pin (PDN_UART) for UART RX and TX. So the PD_UART-Pin needs to be connected to the Raspberrry Pis RX-Pin directly and to the TX-Pin with an 1kOhm resistor. You can read more about this in the datasheet from Trinamic.

Because the TMC2209 use one shared pin for transmit and receive in the UART communication line, the Raspberry Pi also receives what it sends, Well, the Pi receives 8 bits from itself and 4 bit from the driver. So the Pi receives a total of 12 bits and only the last 4 needs to be used.

<img width="403" alt="TMC2209_UART_IOIN_Read" src="https://user-images.githubusercontent.com/8201379/165303639-f168a596-0797-4e7b-9b3f-e4503cd2a9d0.png">
