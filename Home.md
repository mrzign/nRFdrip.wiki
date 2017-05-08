## Welcome to the nRFdrip wiki!

Here you will find all necessary information and guides needed to get the nRFdrip up and running

### Getting started

The nRFdrip does not contain any firmware from the beginning. In order to flash the nRFdrip with firmware you will need to

- **Step 1:** Download and install [nRFgo Studio](https://www.nordicsemi.com/eng/Products/2.4GHz-RF/nRFgo-Studio) by clicking on the **Downloads** tab and then choosing win32/win64 version. 
- **Step 2:** Download the nRFdrip [firmware](https://github.com/mrzign/nRFdrip/blob/master/Resources/Firmware/nRFdrip_P1A_51SDK10_v100a.zip). It consists of two files, a softdevice and an application

- **Step 3:** Make sure your nRFdrip power switch is in **OFF** position and connect your JLINK debugger to the nRFdrip 4-pin debug connector according to the pictures below.

  ![](https://github.com/mrzign/nRFdrip/blob/master/docs/images/nRFdrip_debug.png)![](https://github.com/mrzign/nRFdrip/blob/master/docs/images/nRFdrip_debug_2.png)

- **Step 4:** Move the power switch to **ON** position and connect your JLINK debugger to an USB port on your PC.

- **Step 5:** Start nRFgo Studio and select 
  1. `nRF5x Programming` under `Device Manager`
  2. Click on the tab `Program Softdevice`
  3. Click on `Browse..` and select the hex-file ending with "..._softdevice.hex" from the downloaded nRFdrip firmware
  4. Click on `Program`

  ![](https://github.com/mrzign/nRFdrip/blob/master/docs/images/nRFgo_1.png)

  5. Click on the tab `Program application`
  6. Click on `Browse..` and select the hex-file starting with "nRFdrip_P1..." from the downloaded nRFdrip firmware
  7. Click on `Program`

  ![](https://github.com/mrzign/nRFdrip/blob/master/docs/images/nRFgo_2.png)

- **Step 6:** If it was successfully flashed, the RED LED will lit up solid and the BLUE LED will start flashing. Now move the power switch to **OFF** position and disconnect your JLINK debugger from your PC.
- **Step 7:** Disconnect your JLINK debugger from the nRFdrip. Put your finger on the battery and hold back the PCB while gently lifting the debugger connector from the pin header.
- **Step 8:** Congratulations. Your nRFdrip is flashed with the latest firmware. Now it is time to configure the uploader phone.

[Configure the phone app](https://github.com/mrzign/nRFdrip/wiki/Configure-the-phone-app)