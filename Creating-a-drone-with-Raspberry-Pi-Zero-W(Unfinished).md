Welcome to the Drone_using_Raspberry_Pi_ZeroW wiki!
![Photo0001](images/Photo0001.jpg)
![Photo0002](images/Photo0002.jpg)
![Photo0003](images/Photo0003.jpg)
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
And configure Wifi and SSH.
Omitting instruction here because it should be common.
Also, create an account for development work. You may use default 'pi' account though.
After you create your account, add user to these groups:
* sudo
* dialout
### 2. Green LED flushing
Make Pi Zero green LED flushing every time.
When kernel is down, green LED stops blinking.
This is useful to check your Pi Zero is up and running.
```
# Login to your Raspberry Pi Zero via SSH. Then:
$ sudo echo 'dtparam=act_led_trigger=heartbeat' >> /boot/config.txt
```
After that, reboot it. You will see your green LED blinking.
### 3. Raspi-config
Enable Raspi Camera - for UV4L

Disable Serial Console - for Telemetry

Enable I2C - for Altutude Sensor.

After Reboot, Check if you can use /dev/serial0 and /dev/serial1
```
 $ ls -ld /dev/serial*
drwxr-xr-x 4 root root 80 Dec  8 04:36 /dev/serial
**lrwxrwxrwx 1 root root  5 Dec  8 04:36 /dev/serial0 -> ttyS0**
**lrwxrwxrwx 1 root root  7 Dec  8 04:36 /dev/serial1 -> ttyAMA0**
```

### 4. 

### 3. Install UV4L
Using Stretch version of UV4L. See also http://www.linux-projects.org/uv4l/installation/
```

```

## Configure Betaflight

# References