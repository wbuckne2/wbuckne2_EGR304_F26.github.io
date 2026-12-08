---
title: HardwareV2.0
tags:
- tag1
- tag2
---

# Hardware V2.0

## Overview

If a Version 2.0 of the speaker subsystem were developed, the overall design would remain similar because the final hardware successfully demonstrated the primary goal of producing audio through the speaker. However, several changes could simplify the hardware and make integration and troubleshooting easier. The main improvements would be removing the unused external SPI DAC circuitry, and improving PCB silkscreen labeling around the test points.

## Removal of the External DAC

The original hardware included an MCP4911 external DAC in addition to the DAC available on the PIC18F57Q43 Curiosity Nano. The external DAC was originally included to provide an alternative audio source and additional redundancy. However, using the external DAC would have required additional SPI communication and software development. Due to the limited amount of time available for hardware assembly and testing, the external DAC was not implemented during the final demonstration. Instead, the onboard DAC was used successfully to generate the required audio signal.

With a better understanding of the project timeline, Version 2.0 would remove the MCP4911 and its associated SPI connections and support components. The onboard DAC was sufficient for the intended speaker output, making the additional DAC unnecessary for the demonstrated application. Removing it would reduce the component count, PCB routing, software complexity, cost, and number of possible failure points. The additional PCB space could instead be used to improve component spacing or provide easier access to debugging connections.

## Improved Test Point Labeling

The PCB included several test points for measuring important voltages and signals during hardware testing. These were useful during troubleshooting, but their purpose could have been made clearer directly on the PCB. In the current design, identifying a test point may require referring back to the schematic to determine which signal is connected to it.

For Version 2.0, each test point would have a clear silkscreen label identifying the associated signal, such as `5V`, `GND`, `2.5V`, `DAC_OUT`, and `MCP_OUT`. The labels would be positioned close enough to the test points to make their purpose immediately recognizable without interfering with pads or other silkscreen features. This would make oscilloscope and multimeter measurements faster and reduce the possibility of probing the wrong location during troubleshooting.
