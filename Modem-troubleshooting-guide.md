## Modem is unable to detect eSIM

### Design related
- Check the board schematics, in particular, the eSIM power supply and interface to the modem.  Refer to Chapter 3 in the eSIM [Datasheet](https://www.infineon.com/cms/en/product/security-smart-card-solutions/optiga-embedded-security-solutions/optiga-connect/optiga-connect-iot/).

- Make use of the [CAD files](https://github.com/Infineon/optiga-connect-iot/tree/master/support/PCB-Design) for the eSIM layout in the board PCB.

- Verify that the modem SIM_VCC pin can deliver sufficient power to the eSIM and other components on the ISO7816 lines.  Consider that:
    - An eSIM may require a higher current than a classic SIM card.  Refer to Chapter 4 in the eSIM [Datasheet](https://www.infineon.com/cms/en/product/security-smart-card-solutions/optiga-embedded-security-solutions/optiga-connect/optiga-connect-iot/).
    - Since an eSIM is non-detachable, components for ESD protection (diodes, eClamp IC) may be unnecessary.

### Board related
- if eSIM is soldered to a SIM card slot, verify that the eSIM pins are electrically connected to the modem pins
    
    
### Configuration related
- verify that modem SIM detection pin is disabled; hot-swap feature is disabled
    <link to Modem SIM detection pin>

- if modem can support multiple SIM devices, verify that the eSIM is selected, usually by sending the appropriate AT command.  Refer to the modem AT Command Guide.

    

## Modem is unable to attach to the network

- verify that eSIM EIDs have been registerd with TATA
- verify that eSIM data subscription plan has not expired
- verify that the data quota has not been reached
- verify that the APN "move.dataxs.mobi" has been set using AT+CGDCONT
- (if your application requires IPv6 but is unable to get an IPv6 address) contact your TATA representative for support.


## Modem is unable to send and receive SMS
- contact your TATA representative for the SMS-add on package
- verify that your SMS quota has not been reached

## Modem is unable to download a profile or switch profile
- verify that the modem is compatible with eSIM IoT
    <link to compatibility list>
