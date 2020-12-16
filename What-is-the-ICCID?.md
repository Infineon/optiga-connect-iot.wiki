# Integrated Circuit Card IDentifier (ICCID)

An ICCID is the unique number to identify each `Profile` in an eUICC. <br>
It is stored in the eUICC<br>
The ICCID is defined according to ITU-T recommendation E.118, with the derivation that up to 20 digits are allowed.<br>

# Definition of ICCID

The numbering is based on ISO/IEC 7812-1 (Identification cards – Identification of issuers – Part 1: Numbering system) and
ISO/IEC 7812-2 (Identification cards – Identification of issuers – Part 2: Application and registration procedures). 

The maximum length of the visible card number (primary account number) shall be 19 (18+1) digits and is composed of the following subparts:<br

* Major Industry Identifier (MII);
* Country Code;
* Issuer Identifier;
* Individual Account Identification Number;
* (Parity) Check Digit calculated from the other digits according to the Luhn Algorithm (see ISO/IEC 7812-1, Annex B); Single digit;
Check Digit - Single digit  using the Luhn Algorithm.<br> 

In addition to the parity check digit, OAs may incorporate a validation check device in some location on the card which could be changed when new cards are issued. 
Individual Account Identification Number - length is variable, but every number under one II will have the same length.<br>
This Account Number must be a Unique Identifier within a Issuer Identification Number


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