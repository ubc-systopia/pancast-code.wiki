# Using Simplicity Studio v5

## Creating a new application
The pancast beacon and pancast dongle applications were built from the soc_empty application
To create a new application using soc_empty:
1. Open Simplicity Studio and navigate to the Welcome of Launcher tab
2. Select device and click start, then navigate to the Example Project and Demos tab
3. Find Bluetooth - SoC Empty and select Create
4. Follow the steps on the Project Creation Wizard to finish creating project


## FAQ
1. **The device has crashed and does not restart or log anything when I flash the application. How to fix this?**  
Sometimes if an app is flashed to the wrong device type or the bootloader somehow gets overwritten, the device will stop logging. The only solution we have found so far is to flash the SoC Thermometer app to reset the device and then flash the desired application. To run the SoC Thermometer app, open Simplicity Studio and select the Welcome tab. Once on the device landing page, select the device and click Start. Navigate to the Example Projects and Demos tab, find the Bluetooth - SoC Thermometer Demo and click RUN. 