### 1/14/19

* Raspberry Pi Zero
* GPS Antenna
* Specific testing procedures
* Make sure GNURadio is installed and working
* Equipment: power supply, cables, wires, SD card, bread board, clippers
* Block diagram
* Shopping cart 
* Update our own tasks in the integration project folder. The SDR, Computer, GPS project folders can be used for more specific task relating to those components (or we can just use one if that makes more sense)

### 1/18/19

* Hook up raspberry pi to GNURadio and receive something (FM radio)
* GUI: GQRX
* Active patch antenna, fit on solar panel, surface mounted with connector (ideally), find a few options (talk to electrical team)
* Benchmarking: measure current consumption, real power budget, everything at 5 V

### 1/24/19

* SDR on Raspberry Pi Zero 
* Measure power consumption (bench supply, 5 V input)
* Ask electrical about GPS antenna placement / size
* GPS splitter on board (from KickSat)
* Start PCB layout (PC104/mechanical, GPS/RF Splitter, connector to motherboard, Pi, routing for power)
* 6 pins (Enable pin)
* Make list of hardware to purchase

### 1/28/19
* Pi 3: enough CPU for gqrx. If power draw isn't too large on 3, can use the 3. Turn off other settings (wifi) to help reduce power draw.
* Get power consumption on Pi 3
* GPS power: 3.3 volt trace from electrical, Pi 3 also has a 3.3V pin
* GPS patch antenna materials (mounting: epoxy?) Screw mounting options?
* Order GPS antenna - digikey, etc.
* Power GPS antenna via 1.8V/3.0V/5.5V - can be supplied by RF splitter
* GPS antenna plugs into our board then to the GPS
* Two antennas with RF splitter into GPS
* SkyTrack model of Zac's GPS - Standard COTS model for testing, swap out one for final board
* PCB design for review 1/31, order on 2/4!
* Reference oscillator for testing (GPS lab)
* Plot frequency received for ~5 mins
* Set up on a bench in REx Lab
* CAD files from Eagle for SolidWorks - else bounding box, access ports, etc
* What should our access port be? USB, SD card, ..
* ELECTRICAL: 6-pin connection 
  * 5 V
  * 3.3 V
  * GND
  * UART (TX and RX)
  * GPIO (enable pin, etc.)
* SOFTWARE: Scheduling for turning on/off payload - will be a time to turn on
* Payload will be on for roughly 10 min at a time

### 1/31/19
* Flip GPIO on Pi and put USB connectors on PCB
* Calipers to measure spacing between pins
* Stand-offs
* FTDI
* Powering down: warning signal from motherboard
* RF splitter on chip

### 2/4/19
* Order patch antenna, GPS receivers for testing
* Assemble cart for tonight (GPS, Pis, standoffs)
* Plug SDR into a socket on the board, don't break apart the radio
  * USB to serial (FTDI) on board for this
* External communication port: USB vs SD card access vs UART
  * Likely a USB
  * This may route down to the electrical board for physical access, six pin (2x3) connection to the electrical board
* Board review Thursday (2/7/19), order Friday
* Make bounding box models for our board (SDR, Pi, GPS, Converters)

### 2/7/19
* Match motherboard pin connectors
* Remove VCC3.3 from motherboard
* Run 1PPS into GPIO on Pi (for timing)
* Place UFL connectors right next to chip (small traces, impedance matching)
* Place all GPS stuff together, ground plane for the whole back
* Make sure GPS cables are long enough
* Design rule checker - OSH park eagle file
* Everything can be moved to the topside and back can be ground plane

### 2/11/19
* Software meeting with Zac (choose time)
* Finalize board and connections with electrical
* Bounding box CAD

### 2/21/19
* Don't use FM radio for testing (we will have a much more narrow peak) (or GNURadio over USB)
* Use SDR for Tx, get end-to-end process working
* Piece together hardware, put together order for passive circuitry, FTDI chip
* Frequency Translating block in GNURadio for avoiding DC spike 

### 2/25/19
* Wednesday - get pi on board
* Export matlab realistic frequencies into gnu radio
* Tweak FFT parameters for estimator
* Make sure board model fits with mechanical

### 3/7/19
* ReadComplexBinary
* Correct sample rate when pulling into grc from Matlab 
* Don't need throttle with actual sdr
* Finish board at the end of next week
