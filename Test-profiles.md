# Test Profiles: What are they used for?

During **Device** development, manufacturers are using RF emulator setups to calibrate their cellular modem. <br>
Major manufacturers of such RF emulators are 

* Rhode & Schwarz - [link to product site](https://www.rohde-schwarz.com/products/test-and-measurement/wireless-communications-testers-systems/pg_overview_86247.html)<br>
* Agilent/Keysight - [link to product web page](https://www.keysight.com/en/pc-1000000441%3Aepsg%3Apgr/wireless-network-emulators?nid=-536900143.0.00&cc=FR&lc=fre)<br> 
* Anritsu - [link to product web page](https://www.anritsu.com/en-GB/test-measurement/mobile-wireless/signaling-testers)

In order to be able to connect the device to the RF emulator and perform tests, the manufacturers need an eUICC with a special test profile fitting to the test setup.<br>
Those profiles not only have a static `IMSI`, but also some other parameters like `Applicaiton Key` and `PINs` have special test setup values.<br>
The RF emulator manufacturers as well as the GSMA have developed test profiles:<br>

GSMA has developed 2 profiles:
* [GSM Association Official Document TS.48 - Generic eUICC Test Profile for Device Testing, V2.0, April’20](https://www.gsma.com/newsroom/wp-content/uploads//TS.48-v2.0.pdf)
* [GSM Association Official Document TS.48 - Generic eUICC Test Profile for Device Testing, V3.0 (5G), Sept’20](https://www.gsma.com/newsroom/wp-content/uploads//TS.48-v3.0.pdf)


* Agilent/Keysight: This **test profile** is GSMA based with customized values<br> 

* Anritsu Products web pages:

* Other **Mobile network testing equipment** manufacturers