This page describes the building process of the Payload subsystem of PandaSat

![](https://github.com/aa236b-winter-2019/payload-documentation/blob/master/Images/pandasatlogo.jpg)

# Components Description and Selection 

The first step is to identify the different components neede on the payload board. Building and iterating on the following block diagram, describing the payload subsystem, helps identifying the key parts and the interfacing work.

![](https://github.com/aa236b-winter-2019/payload-documentation/blob/master/Images/Sketch%20Subsystem%20Payload.jpg)

It has been chosen that the payload will use an Software Defined Radio (SDR) to receive the signals from the Tags and process them on board. In order to be able to process the data received, it has been chosen to make use of a single on-board computer, specific to the payload sub-system. Different options have been analysed, namely different models of Raspberry Pi (model B, model B+, zero). The model zero was attractive because of its compactness (smaller, lighter than the classical models of the Pi board) and the possibility to integrate it on the final board in an easier way. Yet, another important constraint is that the board has to support and run the software used for digital signal board. Even if the model B has been used in this preliminary version of the payload board, mainly because of the ease of use and testing (direct accessible USB ports for testing SDR...) and also because it supports GNUradio and gqrx without a lot of efforts, we think that with some modifications a model zero could be more adapted provided that the associated softwar issues would be investigated. We recall the characteristics of the single board computer below.

[Raspberry Pi 3 Model B](https://www.terraelectronica.ru/pdf/show?pdf_file=%252Fds%252Fpdf%252FT%252FTechicRP3.pdf)

### Specifications

* Processor: Quad Cortex-A53, 1.2GHz
* Random Access Memory: 1 GB SDRAM
* Storage: 4GB flash, micro-SD
* Voltage: 5V
* Current: 700 mA
* Dimensions: 85.6 x 56 x 21mm
* Power connector: micro-USB
* Operating System : Linux or Windows 10 IoT
* Connectors (Interfacing): Ethernet, Video Output (HDMI), Audio Output (4x USB 2.0, HDMI), GPIO, micro-SD slot

**Estimated Maximum Power Consumption: 3.5 W (max value)**

Following the same idea, the following SDR module has been chosen, mainly because of its compacteness and performances:

![](https://github.com/aa236b-winter-2019/payload-documentation/blob/master/Images/sdr.png)

The SDR module enables the satellite to 'listen' to the tags and record the frequency shift of the Tag, due to the relative motion of the satellite and the Tags. Yet, in order to locate the Tags at the surface of the Earth when animals come out of the water by exploiting the principles of the doppler shift, the position of the satellite itself has to been known. This is the reason why, the payload board is featured with a GPS Receiver. The model of the GPS receiver has been selected based on the KickSat mission and a regular SkyTraq component (S1216) has been chosen. The model should provide enough accuracy and precision in the position determination of the satellite.

Furthemore, in order to increase the efficicency of the system, as well as its redudancy, two GPS antennas have been positioned on two opposite sides of the CubeSat (between the solar panels). As a consequence, these two antennas have to be connected to the single GPS Receiver. For this purpose, a Splitter is used to interface between antennas and the receiver. The Splitter chosen is the one that has flown on the KickSat mission as well. Two U.FL connectors will also be soldered on the board.

## FTDI

The Raspberry Pi is featured with one serial UART connection. Yet two serial ports are needed, both for the GPS receiver and for the communication with the motherboard. The available UART port is used for the motherboard communication while a UART-USB converter (FTDI) is used to connect one of the USB ports of the Pi board to the GPS Receiver. The design of the FTDI circuit has been copied from the integrated ship built by SparkFun. The same component are used (CH340G main chip) and soldered directly on the main board.

![](https://github.com/aa236b-winter-2019/payload-documentation/blob/master/Images/FTDI.jpg) 

## Main Board

Once all the components have been identified, they need to be interfaced. One of the requirement of the system is to use PC-104 standard PCB. As a consequence all the components, including the Raspberry Pi will be assemble on a PC104 standard board, which dimensions are recalled here:

![](https://github.com/aa236b-winter-2019/payload-documentation/blob/master/Images/image.png)

In fact, as requested by the Mechanical Team, a slightly modified version of the PC104 is used, removing one millimiter on each of the sides in yellow in the picture above, for clerance. This has no real impact on the design of the payload sub-system in itself.

#  Interfacing 

Given the respective dimensions of the PC104 and the Raspberry Pi, it is necessary to find a way to connect the SDR module to the Pi in a different way. We decide to modify the Pi, removing the USB sockets (as well as the Ethernet port, not used). A new USB socket will be soldered on the PC 104 and connect to the Pi, in order to plug the SDR on it.

The interfacing of the payload board with the motherboard is made using 6 pins connectors as the one shown below. This connection with the motherboard brings power and serial connection to the sub-system. A Enable pin might be used to shut down the sub-system from the Pi.

![](https://github.com/aa236b-winter-2019/payload-documentation/blob/master/Images/connector.jpg)

Finally, a requirement of the sub-system is to feature a port allowing testing and programming. For simplicity, and after discussion with the Electrical team, it is decided to add a 6 pin connector on the payload board. This connector will be linked to a USB connection on the motherboard allowing for the required access. This allows us to have access to all subsystems of the PandaSat at only one point.

# Eagle Design

We will first describe the design of the main board using Eagle. The majority of the components used come from the SparkFun library. The Pi model has been found online and as mentioned earlier, the FTDI schematic was directly downloaded from Sparkfun as well. In addition, the GPS Receiver and RF splitter are the same used on the KickSat mission and come from KickSat Eagle files. Below is a picture of the schematic part of the design which can be found on GitHub.

![](https://github.com/aa236b-winter-2019/payload-documentation/blob/master/Images/sch.jpg)

When it comes to arranging the components on the board, different elements have to be considered. The first thing is that the SDR USB socket has to be far enough from the edge of the board. In the first version of the board, the length of the connector of the SDR had not been taken into account and while the board could have still been mechanically mounted, it has been decided to order a new version which takes this into account. Secondly, in order to get a clearer board, it has been chosen to put the FTDI components under the Pi. This is not mandatory and there is other ways to design this part. Yet, as the FTDI part does not have to be accessed directly, this can seem relevant. The board contains two connected ground planes.

The following picture shows the final version of the board:

![](https://github.com/aa236b-winter-2019/payload-documentation/blob/master/Images/Eagle.jpg)

This final version is complete but features some elements that are not present on the board used. Indeed, on the previous version, a few connections were missing on the USB socket and have been arranged. 

Eagle Files were used to create a simple CAD model of the payload sub-system to be transmitted to te mechanicl team:

![](https://github.com/aa236b-winter-2019/payload-documentation/blob/master/Images/CAD.jpg)

The following picture shows the vertical profile of the board, on which we had some mechanical constraints for the integration phase in the satellite:

![](https://github.com/aa236b-winter-2019/payload-documentation/blob/master/Images/vertical%20profile.jpg)

# Fabrication

The board is ordered on [this website](https://bayareacircuits.com/) and received a week after ordering. The following picture shows the first version of the board ordered.

![](https://github.com/aa236b-winter-2019/payload-documentation/blob/master/Images/board%20rev1.jpg).
 
The first step of the building part has been to get rid of the USB/ethernet ports of the Pi. In addition, the header of the Pi has been inverted so that the Pi can be mounted on top of the PC104 board. We get the following result:

![](https://github.com/aa236b-winter-2019/payload-documentation/blob/master/Images/pi.jpg)

Note that other unused components of the Pi, such that the jack and HDMI connectors could be removed as well. We proceed with this version.

The different parts ordered are then soldered on the PC104 and the Raspberry Pi is mounted on the PC104. Some extra wires are used to fix the missing connections on the PC104, as mentioned earlier. Some epoxy is used to cover the exposed surfaces.

Note that the RF splitter has been removed from an older KickSat board and used on the new board.

Most of the techniques used for soldering surface components are described in [this video](https://www.youtube.com/watch?v=3NN7UGWYmBY).

![](https://github.com/aa236b-winter-2019/payload-documentation/blob/master/Images/20190315_131603.jpg)

While soldering, regular testing is made on the different connections to make sure there are no shorts and that every pin is connected as it should, based on the eagle CAD. The USB socket is tested by powering the Pi and connecting a mouse on the connector.


# Software

As mentioned above, the SDR will send the data to the single computer which processes the data on-board, before sending the information to the motherboard and then to the ground, using regular antennas. The role of the software side is to take as an input the radio signals from the Tags that are collected by the SDR and 'extract' the position of these Tags (as well as other potential data coming from sensors on the Tag). We have been focusing on reading the doppler shift of a Tag using GNUradio.

The GNU folder in the repository contain various grc (GNUradio companion) files that are used for transmitting, receiving, and recording radio signals. Notably, several files are in the final phase of testing.
* doppler_trans (shown below)
  * This file reads in a binary file and transmits it on an SDR.
* record_and_track
  * This file records the peak frequency received by an SDR. 
  * The final flight software for PandaSat will be similar to this.
* recording_doppler
  * This file reads in a binary file to test accurate binary files for spoofing.

<img src="https://github.com/aa236b-winter-2019/payload-documentation/blob/master/Images/dopplerTrans.jpg" width="700">

A note about the GRC files: It is important to know the correct sampling frequencies. The SDRs use a much larger sample frequency than some of the other codes. The spoof files are written at 40 kHz while the SDRs operate in the 8 MHz range. The files can be sampled up to this frequency for spoofing and sampled down to this frequency for a smaller FFT range.

The matlab files provided in this repo allow for creating a realistic doppler curve for position estimation testing. There are several included scripts that help with this:
* DopplerSpoof.m
  * This script output a binary file that contains a doppler shift that can be spoofed by GNUradio for testing. 
  * Define orbital elements, a time vector (MJD), and the ground position of the tag.
* SatellitePropagator.m
  * This function uses mean motion to propagate a satellite's orbit
  * This is used in the spoof code to provide the positioning of the satellite
* RotationFcns
  * This folder contains functions for building rotation matrices
  * They are identical to matlab's rotx, roty, and rotz functions
* SpaceMechFCNs
  * This folder contains various functions for orbital mechanics
  * These are used in the satellite propagation function