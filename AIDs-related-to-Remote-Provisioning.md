# What is an AID?

An Application IDentifier (AID) is used to address an application in the eUICC. <br>
The AID has 16 bytes and consists of a <br>

* Registered application Provider IDentifier (RID) of five bytes<br>
followed by a<br> 

* Proprietary application Identifier eXtension (PIX) of 11 bytes.<br>

>AID = RID || PIX

The structure of the AID is defined in ETSI TS 101 220.<br>

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/OPTIGA_Connect_IoT/OPTIGA Connect IoT - AID.svg" width="900" title="OPTIGA Connect IoT - AID">

Fig.: OPTIGA™ Connect IoT - AID<br>

## RID

The RID enables the application provider to differentiate among the different applications offered.<br>
The RID is issued by the ISO/IEC 7816-5 registration authority. 

An International RID is indicated by a leading `A`.<br>
In the case of an eUICC the RID for GSMA is defined as:

>A0 00 00 05 59



RID &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Provider|Country
 ---------------------------- | ------------------------|------------- |
|A000000009|ETSI|France
|A000000087|Third Generation Partnership Project (3GPP)|France
|A000000559|GSMA (GSM Association)|United Kingdom|

## PIX

The coding of the PIX for the AIDs of  ISD-R, ISD-P and ECASD are defined in Annex H of SGP.02 as follows:

The PIX is Byte-No 6 to 16 of the AID.

Byte-No 6 to 7<br>

* Application Code<br>
* Embedded UICC Remote Provisioning and Subscription Management<br>
* Fixed value 10 10<br>

Byte-No 8 to 9<br>
* Not used<br>
* Fixed value FF FF<br>

Byte-No 10 to 12<br>
* Application Provider Code<br>
* Major Industry Identifier<br>
* Telecom 89<br>


Byte-No 13 to 16<br>
* Application Code<br>
* Embedded UICC Remote Provisioning and Subscription Management'<br>
* Fixed value 1010

A subset of the PIX is the TAR (Toolkit Application Reference).<br>
The TAR is used to uniquely identify a second level application (e.g. Toolkit Application).<br> 

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/OPTIGA_Connect_IoT/OPTIGA Connect IoT - AID_detail.svg" width="900" title="OPTIGA Connect IoT - AID details">

Fig.: OPTIGA™ Connect IoT - AID details<br>

### AIDs of the eUICC entities:

Security Domains
The eUICC architecture comprises the following Security Domains for the purpose of Platform and Profile Management:

* The ISD-R is the representative of the off-card entity SM-SR
* The ECASD is the representative of the off-card entity CI
* An ISD-P is the representative of an off-card entity SM-DP. An eUICC can contain more than one ISD-P


The following table lists the predefined AIDs of the three eUICC entities ECASD, ISD-R and ISD-P as per ETSI TS 101 220: 

Name &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;| Value
 ---------------------------- | ------------------------------------- |
|ECASD Application|A0 00 00 05 59 10 10 FF FF FF FF 89 00 00 02 00
|ECASD Executable Load File|can be freely selected by the EUM.
|ECASD Executable Module|can be freely selected by the EUM.
|ISD-R Application|A0 00 00 05 59 10 10 FF FF FF FF 89 00 00 01 00
|ISD-R Executable Load File|can be freely selected by the EUM.
|ISD-R Executable Module|can be freely selected by the EUM.
|ISD-P Application|A0 00 00 05 59 10 10 FF FF FF FF 89 00 XX YY 00 w\ XX YY (00 10 to FF FF)
|ISD-P Executable Load File|A0 00 00 05 59 10 10 FF FF FF FF 89 00 00 0D 00
|ISD-P Executable Module|A0 00 00 05 59 10 10 FF FF FF FF 89 00 00 0E 00