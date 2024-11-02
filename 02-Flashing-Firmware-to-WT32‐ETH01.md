# Step One

Connect the USB to TTL Serial Adapter to your WT32-ETH01:

[image of connection]

Connect the wires according to this diagram:

[diagram]

# Step Two

### Using ESPHome Web

https://web.esphome.io/

We will flash the required firmware to the WT32-ETH01.

1. Download the SomfyController.onboard.esp32.bin file from the releases section of this repository
2. Go to the website link above.
3. Click the connect button on the ESPHome web interface
4. Select the serial port for the RTS device.
5. Choose install.
6. Install your existing ESPHome project dialog appears, click on the choose file button and select the SomfyController.onboard.esp32.bin file. Finally, click the INSTALL button and the firmware will load onto your device.

Once the flash process is complete disconnect any jumpers you have installed to get the device to accept firmware and reboot the device. Then follow the instructions to connect the device to your network in the [Configuring the Software](https://github.com/rstrouse/ESPSomfy-RTS/wiki/Configuring-the-Software) wiki.