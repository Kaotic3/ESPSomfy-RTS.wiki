# Step One

Connect the USB to TTL Serial Adapter to your WT32-ETH01:

[image of connection]

Connect the wires according to this diagram:

[diagram]

# Step Two

### Using ESPHome Web

At https://web.esphome.io/ website.

Download the SomfyController.onboard.esp32.bin file from the releases section of this repository

Click the connect button on the ESPHome web interface and a list of installed serial ports should appear in a dialog. Select the port that your ESPSomfy RTS device is connected to and press connect.

Choose install. When the Install your existing ESPHome project dialog appears, click on the choose file button and select the SomfyController.onboard.esp32.bin file. Finally, click the INSTALL button and the firmware will load onto your device.

Once the flash process is complete disconnect any jumpers you have installed to get the device to accept firmware and reboot the device. Then follow the instructions to connect the device to your network in the [Configuring the Software](https://github.com/rstrouse/ESPSomfy-RTS/wiki/Configuring-the-Software) wiki.