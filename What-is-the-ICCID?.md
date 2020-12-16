# Integrated Circuit Card IDentifier (ICCID)

An ICCID is the unique number to identify a Profile in an eUICC. <br>
It is stored in the eUICC<br>
The ICCID is defined according to ITU-T recommendation E.118, with the derivation that up to 20 digits are allowed.<br>

# Definition of ICCID

The number is composed of the following subparts:<br>

Issuer Identification Number (IIN) - Maximum of seven digits:

* Major Industry Identifier (MII), 2 fixed digits, 89 for Telecommunication purposes.<br>
* Mobile Network Code (MNC), 1–4 digits, as defined by ITU-T recommendation E.164<br>
List of Recommendation ITU-T E.164 assigned country codes Year: 2016<br>
Persistent link: http://handle.itu.int/11.1002/pub/80eefa4f-en<br>

Home Location Register - 2 digits
Individual Account Identification Number - length is variable, but every number under one IIN will have the same length.<br>
This Account Number must be a Unique Identifier within a Issuer Identification Number
Check Digit - Single digit calculated from the other digits using the Luhn Algorithm.<br>

# Example ICCID for OPTIGA™ Connect IoT:

It is a 19-digit (18+1) ICCID:<br>

> ICCID = 8931070820307245732

## Analysis

89 = MII is always 89, 2 fixed digits for telecommunication<br>
31 = Country Code of Netherlands. The related office of our Connectivity partner `TATA Communications` for this solution is located in the Netherlands.<br>
07082030724573 = A sequential individual serial number<br>
2 = Check digit. Single digit calculated from the other digits using the Luhn Algorithm<br>

## Country Code (CC)

You might look up the Country Codes in the 4th. column of these [Tables]() 