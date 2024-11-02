# Step One

Connect the USB to TTL Serial Adapter to your WT32-ETH01:

[image of connection]

Connect the wires according to this diagram:

[diagram]

# Step Two

### Using ESPHome Web

[ESPHome](https://web.esphome.io/)

We will flash the required firmware to the WT32-ETH01.

1. Download the SomfyController.onboard.esp32.bin file from the releases section of this repository
2. Go to the website link above.
3. Click the connect button on the ESPHome web interface
4. Select the serial port for the RTS device.
5. Choose install

[image]

6. In the pop-up box select the SomfyController.onboard.esp32.bin file.
7. INSTALL the firmware onto your device.

[image]

# Step Three

Configuring the software

Disconnect these wires:

[image]

[Configuring the Software](https://github.com/rstrouse/ESPSomfy-RTS/wiki/Configuring-the-Software) wiki.