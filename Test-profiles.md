# Test Profiles: What are they used for?

During **Device** development, manufacturers are using RF emulator setups to calibrate their cellular modem. <br>
Major manufacturers of such RF emulators are 

* Rhode & Schwarz
* Agilent/Keysight
* Anritsu

In order to be able to connect the device to RF emulator and perform tests, the manufacturers need an eUICC with a special test profile fitting to the test setup.<br>

* GSM Association Official Document TS.48 - Generic eUICC Test Profile for Device Testing [link to Test Specification](gsma.com/newsroom/wp-content/uploads//TS.48-v1.0.pdf)<br>

* R&S support thread, please create an account to sign in: [link to support thread](https://teams.microsoft.com/_#/files/General?threadId=19%3Afb551066e87144e78e313085324bbadb%40thread.tacv2&ctx=channel&context=Rohde_Schwarz&rootfolder=%252Fsites%252FOEMSupportTeam%252FShared%2520Documents%252FGeneral%252FTest%2520Profiles%252FRohde_Schwarz)<br>
R&S wireless communication testers products webpage: [link to product site](https://www.rohde-schwarz.com/products/test-and-measurement/wireless-communications-testers-systems/pg_overview_86247.html)<br>

* Agilent/Keysight: This **test profile** is GSMA based with customized values<br> 
Agilent/Keysight support thread: [link to support thread](https://teams.microsoft.com/_#/files/General?threadId=19%3Afb551066e87144e78e313085324bbadb%40thread.tacv2&ctx=channel&context=Agilent%2520Test%2520Profile&rootfolder=%252Fsites%252FOEMSupportTeam%252FShared%2520Documents%252FGeneral%252FTest%2520Profiles%252FAgilent%2520Test%2520Profile)<br>
Product web page:  [link to product web page](https://www.keysight.com/en/pc-1000000441%3Aepsg%3Apgr/wireless-network-emulators?nid=-536900143.0.00&cc=FR&lc=fre)<br>

* Anritsu support web page: [link to support thread](https://teams.microsoft.com/_#/files/General?threadId=19%3Afb551066e87144e78e313085324bbadb%40thread.tacv2&ctx=channel&context=Anritsu%2520Test%2520Profile&rootfolder=%252Fsites%252FOEMSupportTeam%252FShared%2520Documents%252FGeneral%252FTest%2520Profiles%252FAnritsu%2520Test%2520Profile)<br>
Anritsu Products web pages:[link to product web page](https://www.anritsu.com/en-GB/test-measurement/mobile-wireless/signaling-testers)

* Other **Mobile network testing equipment** manufacturers


## Overview
The introduction of Devices with non-removable UICCs presents a need to review best
practice for testing. System simulator-based Device testing for industry certification schemes such as GCF and PTCRB has traditionally expected the necessary Test Profiles to be made available via removable test UICCs.
As the industry moves towards widespread usage of eUICCs, testing of Devices fitted with
eUICCs becomes less clear. The opportunity therefore exists to normalise the way in which
Test Profiles for eUICCs will be available, and configurable, for industry standardised testing.
The Generic Test Profile described in this document is the result of an interest group of the
test industry, Device manufacturers and network operators.

* It is designed to work only on defined test networks, aligned to specific technologies
and their associated test specifications, as referenced by global industry certification
schemes<br>

* It has been developed with the intention that it be an included Test Profile in eUICCs.
Whilst the Generic Test Profile is expected to be the default Test Profile on eUICCs, it does not preclude the existence of other Test Profiles for purposes outside the scope of this document.<br>

The persistent inclusion of the Test Profile in eUICCs removes the need for:

* specific test hardware or test eUICCs
* specific test platforms with proprietary virtual server
* bypassing the eUICC, or modifying device hardware to enable conformance testing

## Scope
This document addresses the necessary definitions, preconditions and processes around
the Generic Test Profile in the scope of testing and certification of a Device, for example preconditions for radio frequency and protocol testing defined by 3GPP specifications.
This document addresses testing of Devices incorporating eUICCs that support remote SIM
provisioning as specified by the GSMA for M2M [2] and Consumer Devices [5]. 

This content is intended for:<br>

* Device manufacturers<br>

This GSMA Test Specification<br>

* describes different testing use cases
* provides a general description of the whole testing process
* details modifications required for the actual testing
* describes the Generic Test Profile content


# My text for measurment equipment
Radio Communication Test Stations with Base station emulation functionality for RF Measurements and Protocol Tests.

Note:<br>
We already had one customer case on Test Profiles:<br>
Neoway is helping EDMI to do the CE test for eSIM<br>
Test Profile e.g. have a pre-defined IMSI: IMSI #: 0010 1012 3456 063<br>

Our customer EDMI (they received our OPTIGA Connect OC2321 via Arrow last month) now request us to: 
Have the pre-defined IMSI number (shown below) in our eSIM which need to be used in the test lab (CE test house). 
CE test house needed this to be configured to connect to their CMW500 tester.
(Should be this one: https://www.rohde-schwarz.com/us/product/cmw500_overview-productstartpage_63493-10844.html )
It's because Olivier Carron checked on the Keysight Wireless Test Setup info pages he found, in their 'Test USIMs' offering that not only the IMSI is static, but also some other parameters like Applicaiton Key and PINs seem to have special test setup values. See here: https://www.keysight.com/main/editorial.jspx?ckey=2514141&id=2514141&cc=DE&lc=ger&jmpid=zzfindusim<br>
A special Rhode & Schwarz test profile (Ref: ROHDE&SCHWARZ CMW-Z06), 
which is not available publicly and  is distributed by R&S directly. 
VALID has it and is willing to prepare new samples for us. 

EDMI eSIM CE test already done and PASSED 