## Modem is unable to detect eSIM

### Design related
- verify PCB schematics against datasheet / reference design circuit
    <link to product web page where datasheet is kept>

- verify PCB layout against CAD footprint files
    < link to CAD files>

- verify that the modem can deliver sufficient power to the eSIM via the SIM_VCC pin
    - eSIM may consume higher current than a classic SIM card
    - Since an eSIM is non-removable, consider removal of ESD protection diodes and eClamp IC for eSIM.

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
