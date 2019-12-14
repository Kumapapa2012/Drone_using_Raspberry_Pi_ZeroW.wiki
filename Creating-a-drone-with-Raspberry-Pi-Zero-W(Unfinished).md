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

## Setting up Raspberry Pi on drone.
I used Raspbian Buster as a base OS. But if you prefer Stretch it should be OK.
### 1. Install Raspbian Buster Lite
Get Image from https://www.raspberrypi.org/downloads/raspbian/
And configure Wifi and SSH.
Omitting instruction here because it should be common.
Also, create an account for development work. You may use default 'pi' account though.
After you create your account, add user to these groups:
* sudo
* dialout
From next, all instructions assume you did Login to your Raspberry Pi Zero via SSH.

### 2. Green LED telling you kernel status.
Make Pi Zero green LED flushing every time.
When kernel is down, green LED stops blinking.
This is useful to check your Pi Zero is up and running.
```
$ sudo echo 'dtparam=act_led_trigger=heartbeat' >> /boot/config.txt
```
After that, reboot it. You will see your green LED blinking.
### 3. Raspi-config
Enable Raspi Camera - for UV4L

Disable Serial Console - for Telemetry.

Enable I2C - for Altutude Sensor.

After Reboot, Check if you can see /dev/serial0 and /dev/serial1:
```bash
 $ ls -ld /dev/serial*
drwxr-xr-x 4 root root 80 Dec  8 04:36 /dev/serial
**lrwxrwxrwx 1 root root  5 Dec  8 04:36 /dev/serial0 -> ttyS0**
**lrwxrwxrwx 1 root root  7 Dec  8 04:36 /dev/serial1 -> ttyAMA0**
```

### 3. Install UV4L
Using Stretch version of UV4L. See also http://www.linux-projects.org/uv4l/installation/

```bash
$ sudo -s
# curl http://www.linux-projects.org/listing/uv4l_repo/lpkey.asc | sudo apt-key add -
# echo 'deb http://www.linux-projects.org/listing/uv4l_repo/raspbian/stretch stretch main' >> /etc/apt/sources.list
# apt update && apt upgrade
# apt install uv4l uv4l-raspicam uv4l-server uv4l-raspicam-extras uv4l-demos
```
Configure your UV4L Config. In my case, changed resolution to 640x360.
Find '# raspicam driver options' in file '/etc/uv4l/uv4l-raspicam.conf' then change:
```bash
# nano /etc/uv4l/uv4l-raspicam.conf
--------------------------------
# width = 640
# height = 480
width = 640
height = 360
```
After that run this:
````bash
# service uv4l_raspicam restart
````
And from your browser, open this url:
http://your-raspi-zero-w-ip:8080/stream
You should see video from camera on your drone.

### 4. Install SBUS Controller service.
Very simple server. Accepts 1 connection only.
Receives controller data as much as possible and picks the last frame.
I used TCP instead of UDP because there were too many loss and invalid order.


## Setting up Raspberry Pi on ground control.


## Configure Betaflight

# References




/usr/share/uv4l/www/
