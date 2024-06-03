# What is this?
An embedded software to control an automatic sliding door for my Chicken Coop

## System description
- the door is sliding up/down, motorized with a DC motor saved from the bin (Ref: Somfy ref. Sonesse 30 RTS 24V). 
- The motor is powered from an old 12V lead car battery. I use a boost regulator (cheap XL6009 from AliExpress) to increase the voltage to 24V. The motor standby consumption is ~1W so need to cut power when motor is not used in order to save the battery.
- This motor is controlled by a radio wall switch (Somfy Smoove Origin RTS). 
- the luminosity is measured with a simple photoresistor from Adafruit.
- To control all those element, I use an old Microchip demoboard (ref. "44-pin DemoBoard") provided when buying my Microchip Pickit3 many years ago. This board is populated with a MCU PIC18F45k20. However, this board can be easily replaced by an Arduino or any development board.
The MCU is in charge of getting the light luminosity by an ADC reading of the photoresistor (via a resistor bridge divider), then simulate a press on the radio remote controller (drawn the button to GND). By this way the remote controller will send an open or close order via a 433MHz radio message.
- the demo board, MCU and remote controller are powered from the 12V battery via a buck regulator (3.3V/300mA)
- the 12V battery is charged via a small solar pannel and a cheap Chinese MPPT regulator.
- Finally I create a rack and pinion to convert the motor rotation movement into a sliding up/down movement. I 3D print those parts. You can find it [here](https://www.thingiverse.com/thing:6625012)

## Cost
- DC motor: free from trash
- remote controller: free from trash
- 12V battery: free (dead for car usage but still ok to run a motor)
- demoboard: free when buying a pickit (can be replaced by an Arduino clone for less than 5€)
- Kit solar pannel 25W + MPPT:30€
- regulator buck, boost, photodiode, some passive components, wire, connector: less than 10€
- plastic box: 1€
- 3D part: free or few € if you have access to a 3D printer

Total < 50€

## Software tools:
- IDE: Microchip MplabX v6.20
- compiler: Microchip XC8 v2.46(free edition)


![complete Door](https://cdn.thingiverse.com/assets/65/82/f4/c4/7a/0b8a0b6c-da58-4d36-8c17-6b0e64d750fb.jpg)

![Electronic controller](https://cdn.thingiverse.com/assets/2b/51/e9/10/a5/320509a3-40c1-4054-8508-f6b1efa82670.jpg)