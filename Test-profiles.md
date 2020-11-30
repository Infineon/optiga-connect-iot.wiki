# Test Profiles: What are they used for?

During **Device** development, manufacturers are using RF emulator setups to calibrate their cellular modem. <br>
Major manufacturers of such RF emulators are 

* Rhode & Schwarz
* Agilent/Keysight
* Anritsu

In order to be able to connect the device to the RF emulator and perform tests, the manufacturers need an eUICC with a special test profile fitting to the test setup.<br>


This GSMA Test Specification<br>

* describes different testing use cases
* provides a general description of the whole testing process
* details modifications required for the actual testing
* describes the Generic Test Profile content

* GSM Association Official Document TS.48 - Generic eUICC Test Profile for Device Testing [link to Test Specification](gsma.com/newsroom/wp-content/uploads//TS.48-v1.0.pdf)<br>

'Test USIMs' offering that not only the IMSI is static, but also some other parameters like Applicaiton Key and PINs seem to have special test setup values

* R&S wireless communication testers products webpage: [link to product site](https://www.rohde-schwarz.com/products/test-and-measurement/wireless-communications-testers-systems/pg_overview_86247.html)<br>

* Agilent/Keysight: This **test profile** is GSMA based with customized values<br> 
* Product web page:  [link to product web page](https://www.keysight.com/en/pc-1000000441%3Aepsg%3Apgr/wireless-network-emulators?nid=-536900143.0.00&cc=FR&lc=fre)<br>

* Anritsu Products web pages:[link to product web page](https://www.anritsu.com/en-GB/test-measurement/mobile-wireless/signaling-testers)

* Other **Mobile network testing equipment** manufacturers