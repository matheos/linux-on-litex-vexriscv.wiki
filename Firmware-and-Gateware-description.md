DAPHNE (Detector Electronic for Acquiring Photons from Neutrinos) is an instrumentation module for the PDS (Photon Detection System) at the DUNE experiment in FERMILAB. DAPHNE is designed to digitize the analog signals coming from the Photon Detection Sensors of the Single Phase in the Cold Electronics side of the TPC. DAPHNE is the first instrumentation module after the TPC interface, on the warm side. The next ideas will help to understand the architecture and the way to control it. The next constraints are considered mandatory for the design:
* Signal-to-noise > 4             (SP-PDS-14)
* < 1 us time resolution         (SP-FD-4)
* < 1 kHz dark noise rate         (SP-PDS-15)
* 2000 PE dynamic range         (SP-PDS-16)

Moreover, the next design constraints are considered for granularity, and in order to guarantee signal description:

* 40 Channel granularity
* 14-bit resolution
* 65 MSPS
* High SNR
* Power supply for the active ganging
* Increase the bandwidth of the output (6.6Gb/s)

“The quantitative requirements for the system are driven by many FD level specifications that affect signal size sensitivity, signal to noise (S/N), timing resolution, event size and data transfer limits from the DAQ, power needs and dissipation limits, channel density and channel count, and cost.” 

DAPHNE consists of an Artix-7 FPGA as the main processing unit, driving the Analog Front end Electronics, and streaming to the DAQ directly. An ST microcontroller loads bitstream to the FPGA and controls a matrix of configuration registers in the FPGA due to a parallel interface. The communication to the slow control is a Fast Ethernet driven by the ST microcontroller with support for full TCP/IP. A custom low noise power has been designed because of the Artix power requirements and booting processes. DAPHNE  provides 40 analog inputs with a custom power supply for each of the PD channels at the cold electronics side. The digitization stage is driven by 5 AFEs 5808A by Texas instruments performing a 65MSPS, with 8 analog channels at 14-bit resolution each one. DAPHNE achieves the correct impedance coupling for the active ganging of the photomultipliers. AFEs are chosen due to the ASIC into the package provides many features for the signal amplification at a very low cost. 

DAPHNE also supplies a bias voltage of 55V reconfigurable by hardware and a digitally controlled trim voltage (0 V-4.096 V) to the cold electronics. Another digital voltage reference for the analog signal conversion is a voltage reference that sets the reference into the AFE Voltage Controlled Attenuator. All these signals are driven by DACs attached to the FPGA.

Data transfer from DAPHNE reaches a top speed limit of 6.6 Gb/s at the DAQ interface in each of the two SFP transceivers. As the input data transfer for FELIX protocol is 9.8Gb/s, the desired frequency for the link is 4.8Gb/s.

The power supply required for one DAPHNE FEB is a low noise 48V ranging from 25W to 30W. It supports internally +1V, +1.2V, +1.8V, +2.5V, +3V, +3.3V, +5V, … by hardware, a power booting for the FPGA in the following sequence: 

#Graph from the booting sequence of the artix#
