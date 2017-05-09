### Configure the xDrip-plus app
Once the xDrip-plus is installed you are ready to configure it.

- **Step 1:** Click the menu and enter `Settings` -> `Cloud Upload` -> `MongoDB`
   - Turn on `Enable Nightscout Mongo DB sync`
   - Edit the `Mongo DB Uri` to contain the credentials and database info created when setting up the Nightscout cloud service (described at the Nightscout Wiki)
- **Step 2:** Go back to Settings menu and change `Hardware Data Source` to `xBridge Wixel`
   - A new menu entry appears, `Dexcom Transmitter ID`. Change it to match your unique Transmitter ID. If you do not know the transmitter ID, it can be found in your Dexcom G4 receiver under `Settings`->`Device Info`
- **Step 3:** Go back to Main menu and enter `Bluetooth Scan`
   - Turn on the nRFdrip by moving the side switch to its lower position, towards the USB connector ([see picture](https://github.com/mrzign/nRFdrip/blob/master/docs/images/nRFdrip_debug.png))
   - The nRFdrip shall now indicate solid RED and blink BLUE
   - Click on `Scan` in the upper right corner in the app and select the device **nRFdrip_****** once it appears (**** are unique characters from the device Bluetooth address)
   - The nRFdrip shall now only indicate solid BLUE. If RED is still indicated, the Transmitter ID have not been successfully transmitted to the nRFdrip. This could be due to wrong xDrip-plus version or due to `Hardware Data Source` is not set to `xBridge Wixel`.

**NOTE:** When the nRFdrip successfully receives a data packet from the CGM sensor, it will indicate GREEN and then put itself to sleep. During sleep **NO** indication will be seen. It will wake up when it expects to receive the next data packet from the CGM sensor (each 5 min) and indicate shortly, then put itself back to sleep.
 
- **Step 4:** Go back to Settings menu and change `Hardware Data Source` to `xBridge Wixel`...again (since the app seems to forget it when connecting to a new device)
- **Step 5:** Select `Less common settings` further down in the settings menu and 
   - Check `Run Collector in foreground` (recommended)
   - Check `Display Bridge Battery` (it will make the nRFdrip battery level visible in the graph chart view)
   - Enter `Bluetooth Settings` and uncheck `Bluetooth Watchdog`
- **Step 5:** Go back to main menu and select `Start Sensor` and complete the questions.
- **Step 6:** After two values are received (10 minutes) it should require two BG values for calibration
- **Step 7:** Enter the main menu and choose `Enter double calibration` and enter the two BG values
- **Step 8:** Congratulations, you've done it!

For further details of the nRFdrip indications, states and the xDrip-plus UI, see the [nRFdrip manual](https://github.com/mrzign/nRFdrip/wiki/nRFdrip-Manual)

Go back to [main](https://github.com/mrzign/nRFdrip/wiki)