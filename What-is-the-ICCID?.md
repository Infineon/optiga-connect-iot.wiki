# Integrated Circuit Card IDentifier (ICCID)

The ICCID is the unique number to identify a Profile in an eUICC. <br>

ICCID is defined according to ITU-T recommendation E.118, with the derivation that up to 20 digits are allowed.<br>


# Example ICCID for OPTIGA™ Connect IoT:

It is a 19-digit (18+1) ICCID:<br

> ICCID = 8931070820307245732

## Analysis

89 = MII is always 89, 2 fixed digits for telecommunication<br>
31 = Country Code of Netherlands. The related office of our Connectivity partner TATA for this solution is located in the Netherlands.
07082030724573 = A sequential individual serial number<br>
2 = Check digit. Single digit calculated from the other digits using the Luhn Algorithm<br>

## Country Code Examples