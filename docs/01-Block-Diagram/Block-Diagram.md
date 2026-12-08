---
title: Individual Block Diagram
tags:
- tag1
- tag2
---

## Overview
This is a block diagram of my planned circuit for group 105. The main component that I have chosen for the project is a speaker, with an amplifier to help drive the speaker. As a team we decided to have power all be supplied by the primary boards VBUS, and then transfer that power over through the 8-pin connector on the boards. Similarly we are using UART as our main method of communication between boards, hence the RX and TX connections. We also determined that we are doing a wheel and spoke setup, meaning we have a singular main board, with all of the communication going through that board before heading off to other sections. 


![Individual Block Diagram](individual-block-diagram-Buckner.drawio(4).png)


## Final Implementation 

The block diagram shows how the speaker subsystem converts an output from the PIC18F57Q43 Curiosity Nano into an audible signal. During the final demonstration, the PIC's onboard DAC was used to generate the analog audio signal. The MCP6004 op-amp buffers this signal before the BD139/BD140 push-pull output stage provides the additional current needed to drive the speaker. The speaker then provides the audible output required by the RadioLink system. An external MCP4911 DAC was also included in the design as an alternate audio source, providing additional flexibility and redundancy if needed.

The original design included the MCP4911 external DAC, which would require additional communication and configuration between the PIC and the DAC. Due to the limited amount of time available for final hardware assembly, testing, and troubleshooting, this portion of the design was not implemented for the final demonstration. Instead, the onboard DAC of the PIC18F57Q43 was used because it provided a simpler method of generating the required audio signal and allowed more time to verify the amplifier, speaker output, and communication between boards. The external DAC circuitry was retained in the design so it could still be implemented in a future revision.

The power section accepts the available 9 V DC input and uses an LM7805 voltage regulator to provide the regulated 5 V supply required by the electronics. The PIC also provides communication and debugging functions. UART connections allow the speaker subsystem to communicate with the other boards in the RadioLink system, while the ribbon connector provides the required RX, TX, and ground connections. Red and blue LEDs provide visual debugging indicators, and the pushbutton provides a manual debugging input. Together, these elements allow the subsystem to provide reliable audio output while also supporting communication, testing, and troubleshooting.


[View the Block Diagram from Draw.io](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=classic&highlight=0000ff&edit=_blank&layers=1&nav=1&dark=auto#G14g2L33H_cnIEEoyhPeoQeffEwOCxwsi0)