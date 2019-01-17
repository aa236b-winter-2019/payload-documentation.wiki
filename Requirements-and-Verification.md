No. | Requirements | Verification
:---: | --- | ---
1 | The payload shall conform to the mechanical specifications of  <br /> the PC/104 Specification v2.6 | Line by line review of guidelines <br /> Design Check Rule (DCR) in accordance with PC104 Standard on PCB design software
2 | Materials used shall be compliant with the outgassing specifications in  <br /> the CubeSat Design Specification rev. 13 | Accounted for in hardware selection
3 | The payload shall include a single-board computer capable  <br /> of running GNURadio | Accounted for in hardware selection and bench testing
4 | The payload shall include a software-defined radio with  <br /> a frequency stability of a 0.5 ppm or better capable of receiving signals  <br /> from 400-440 MHz | Accounted for in hardware selection <br /> Testing with real signals using a radio emitter simulating Tags
5 | The payload shall include a GPS receiver for  <br /> precision timing and orbit determination | Accounted for in hardware selection (SkyTraq S1216)
6 | The payload interface with the motherboard shall include  <br /> regulated power, a UART serial data connection between the single-board  <br /> computer and the ARM microcontroller, and a master enable pin  <br /> to that completely powers off the payload when pulled low | Verified by data sheet and testing with electrical team 
7 | A port to allow programming of the single-board computer shall  <br /> be accessible from the outside of the spacecraft | Interfacing with mechanical team