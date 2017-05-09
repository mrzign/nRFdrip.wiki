### Welcome to the nRFdrip wiki!

Here you will find all necessary information and guides needed to get the nRFdrip up and running, how to configure the phone and, if you like, what you need to start developing your own code on nRFdrip

### Quick set-up guide
The nRFdrip does not contain any firmware from the start. The following steps are needed to get it up and running
1. Start with [flashing nRFdrip with firmware](https://github.com/mrzign/nRFdrip/wiki/Flash-nRFdrip-with-firmware)
2. If you do not have a Nightscout site, you will need to follow the "_Set Up Nightscout for the First Time_"
guide on the [Nightscout wiki](http://www.nightscout.info/wiki/welcome/nightscout-with-xdrip-wireless-bridge)
3. Download the latest nightly build of the xDrip-plus app from the [xDrip-plus site](https://github.com/NightscoutFoundation/xDrip/releases) and install it on your phone. You might need to enable "_Unknown sources_" under `Settings->Security->Unknown Sources` on your Android phone to be able to install it.
4. [Configure the phone app](https://github.com/mrzign/nRFdrip/wiki/Configure-the-phone-app)
5. Learn how to use and interpret the nRFdrip by looking in the [nRFdrip manual](https://github.com/mrzign/nRFdrip/wiki/nRFdrip-Manual)

### nRFdrip software development environment
The nRDdrip project source code was developed with Eclipse, the GNU compiler collection (GCC), and the GNU Debugger (GDB).
Eclipse IDE for C/C++ Developers can be found [here](http://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/neon3).

A great tutorial of how to set up the complete environment can be found [here](https://devzone.nordicsemi.com/tutorials/7/)