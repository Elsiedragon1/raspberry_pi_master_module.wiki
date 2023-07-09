# Configuring the Raspberry Pi

## Instructions for setting up a headless RPi from install

- [Setting up headless RPi](https://www.hackster.io/435738/how-to-setup-your-raspberry-pi-headless-8a905f)

## Configuring the UART

Serial setup involves changing some settings to get access to the superior hardweare UART that is used for bluetooth. This means bluetooth will be disabled on the Pi, but I think this is a fair sacrifice for a proper serial implementation.

- [Configure UART](https://spellfoundry.com/2016/05/29/configuring-gpio-serial-port-raspbian-jessie-including-pi-3-4/)

The important thing here is to enable the serial in `raspi-config`, not enabling the serial login script, but just the serial port. Then disable the bluetooth by changing `sudo nano /boot/config.txt` by adding `dtoverlay=pi3-miniuart-bt`(RPi3) / `dtoverlay=miniuart-bt` (RPi4) at the bottom.

`/dev/serial0` should now point to `/ttyAMA0` (Check with `ls -l /dev`)

## GPIOs

GPIOs need to be enabled to control the TX and RX Enable pins on the MAX485 breakouts (See minimalmodbus ection below). I have set up GPIO 7 (aka Pin 4) as the pin to control the Enable pins.

The RPi GPio pins are only 3v3 tolerant so it is important to use a level shifter between the RPi pins and the MAX485.

| Pin | GPio | Connection |
| --- | --- | --- |
| 4 | 7 | DE and RE (Via Level Shifter) |
| 14 | TX | DI (Via Level Shifter) |
| 15 | RX | RO (Via Level Shifter) |
| 3.3 | - | Level Shifter LV |
| 5V | - | Level Shifter HV and MAX485 VCC |
| GND | - | Level Shifter GND and MAX485 GND |

## minimalmodbus

[minimalmodbus](https://github.com/pyhys/minimalmodbus) provides the modbus communication protocols on the Pi. However, there is no direct control over the TX and RX Enable pins from within the software.

[This page](https://minimalmodbus.readthedocs.io/en/stable/serialcommunication.html#controlling-the-rs485-transmitter) describes the methods available for controlling these pins, including a method for controlling the pins manually in code ([Pull Request](https://github.com/pyhys/minimalmodbus/pull/70)).

> This is what I have done for now just to get something up and running 04/05/23

If you are going to use the modified minimalmodbus, remove the minimalmodbus installation from python:

`pip uninstall minimalmodbus`

The downside is that this most likely limits transmission to 9600 Baud, but even at these speeds it is possible to get a pretty responsive interface if we're mindful to conserve bandwidth where possible.

> More investigation needed!

The signal I am getting is still pretty noisey, so I am continuing to investigate.

## Serial
To get around the latency in GPIO switching I have an arduino as a controller, which is seperately communicating with the RPI over serial. There is a waveshare dongle that looks like we might be able to use the RPi as master as it uses hardware switching but more investigation will be required.

## Node
In an attempt to get the RS485 bus up to 115200 baud, I have removed the RPi from the system and instead an arduino is acting as the Modbus Controller. The arduino is then communicating with the RPi over serial.

### Installing Node
- Download the Binaries from nodejs.org/en/Download
- For the RPi4  the ARMv8 binaries are required
- Extract the archive open a terminal and cd into the folder
- "sudo cp -R * /usr/local/"
- "node -v" and "npm -v" should return version numbers

### Installing the server
- cd into the node directory of the repo
- "npm install"

### Running the server
- "node app.js"
- ~~Then open chromium and point it to localhost:8000~~
- Chromium will autostart when the script is run

However the server is currently starting automatically. There is a config in the .config/autostart directory that runs the app.js file.

