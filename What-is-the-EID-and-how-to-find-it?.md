# What is the EID

EID is the short form of eUICC-ID which is the eUICC IDentifier used in the context of Remote Provisioning and Management of the eUICC.<br>
The EID or eUICC-ID is the unique HW identifier of an embedded Universal Integrated Circuit Card (eUICC)<br> 

## Specification of the EID

* SGP.02 specifies the eUICC IDentifier (EID) as a 32-digit decimal value based upon ITU-T E.118.<br>
The EID begins with the digits '89'. <br>

* SGP.22 defines the EID by reference to SGP.02.<br>

* SGP.29 defines the structure and assignment process for EIDs that begin with digits other than '89'.

## Definition of the EID



## Where to find the EID

* The EID is printed on the eUICC package<br>
* The EID is stored in the eUICC<br>

The EID is stored within the ECASD entity and can be retrieved by the Device at any time using the standard GlobalPlatform GET DATA command by targeting the ECASD as specified in GlobalPlatform Card Specification as follows:

* Select the ECASD using the `SELECT` command with the AID value defined in ETSI TS 101 220
* Send a `GET DATA` command to the ECASD with the Data Object Tag '5A' to retrieve the EID.

## Example: How to read out EID

One option to get the EID is to read it electronically by means of Command-APDUs (Application Protocol Data Unit)<br> 
via the ISO/IEC 7816-UART: 
``` markdown
1) SELECT ECASD: A0 00 00 05 59 10 10 FF FF FF FF 89 00 00 02 00
-> 00 A4 04 00 10 A0 00 00 05 59 10 10 FF FF FF FF 89 00 00 02 00 
<- 90 00

2) GET DATA Tag 5A, EID example= 89034011560010000000000000000121
-> 80 CA 00 5A 12
<- 5A 10 89 03 40 11 56 00 10 00 00 00 00 00 00 00 01 21 90 00
```