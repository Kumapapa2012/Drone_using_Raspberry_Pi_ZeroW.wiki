Welcome to the Drone_using_Raspberry_Pi_ZeroW wiki!
![Photo0001](https://raw.githubusercontent.com/wiki/Kumapapa2012/Drone_using_Raspberry_Pi_ZeroW/images/Photo0001.jpg)
![Photo0002](https://raw.githubusercontent.com/wiki/Kumapapa2012/Drone_using_Raspberry_Pi_ZeroW/images/Photo0002.jpg)
![Photo0003](https://raw.githubusercontent.com/wiki/Kumapapa2012/Drone_using_Raspberry_Pi_ZeroW/images/Photo0003.jpg)
# Motivation

# Hardware
Drone Parts List
Raspberry Pi Zero related parts.

# Software
OS, Softwares, code I wrote

# Building
## Assemble your Drone
### Drone Components.
Assemble and Wire all drone parts Except receiver and VTX.
Those functions will be implemented on Raspberry Pi W.
I choose NOXE F4 with 4-in-1 ESC(See above).

### Wiring your Raspberry Pi Zero W.
Here's Wiring Diagram.
<Picture>
1. Power
I used builtin BEC which can produce up to 3A current.
<Picture Part of Diagram>
<Picture Photo>

2. SBUS 
SBUS is Serial Based protocol and its speed is 100,000 bps, 5V base.
Since Raspbian on Raspberry PI can't handle this speed(can do but difficult), I used USB-Serial converter module.
And I also created an invertor circuit because SBUS requires inverted signals.
Since FC and Raspberry are connected to the same GND, only 1 wire is needed.  
<Picture Part of Diagram>
<Picture Photo>

3. Teremetry
Connect 

## Setting up Raspberry Pi 
I used Raspbian Buster as a base OS. But if you prefer Stretch it should be OK.
### 1. Install Raspbian Buster Lite
Get Image from https://www.raspberrypi.org/downloads/raspbian/

### 2. Raspi-config

### 3. Install UV4L
Uses Stretch version of UV4L. See also http://www.linux-projects.org/uv4l/installation/
```

```

## Configure Betaflight

# References