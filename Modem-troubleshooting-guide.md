## Modem is unable to detect eSIM
### Symptoms
`Check whether the SIM is READY`  
AT+CPIN?  
&nbsp;&nbsp;&nbsp;&nbsp;+CME ERROR: 10  `SIM not inserted`    

`Read the ICCID of the active profile`  
AT+ICCID  
&nbsp;&nbsp;&nbsp;&nbsp;+CME ERROR: 13  `SIM failure`    


### Design-related Causes
1. Check the board schematics, in particular, the eSIM power supply and ISO7816 interface to the modem.  Refer to the **Design-in** chapter in the eSIM [Datasheet](https://www.infineon.com/cms/en/product/security-smart-card-solutions/optiga-embedded-security-solutions/optiga-connect/optiga-connect-iot/).

2. Use the eSIM [CAD files](https://github.com/Infineon/optiga-connect-iot/tree/master/support/PCB-Design) in the PCB layout.

3. Verify that the modem SIM_VCC pin can deliver sufficient power to the eSIM and other components on the ISO7816 lines.  Consider that:
    - An eSIM may require a higher current than a classic SIM card.  Refer to the **Electrical Characteristics** chapter in the eSIM [Datasheet](https://www.infineon.com/cms/en/product/security-smart-card-solutions/optiga-embedded-security-solutions/optiga-connect/optiga-connect-iot/).
    - Since an eSIM is non-detachable, components for ESD protection (resistors, diodes, [eClamps](https://www.semtech.com/products/circuit-protection/esd-emi-filter-devices/eclamp2455k)) may be unnecessary. Their removal will reduce current consumption and save cost.  

4. Review the board schematics / PCB layout with the modem supplier and Infineon application engineer.


### Board-related Causes
- If the eSIM is soldered to a SIM card slot as a prototype, verify that the eSIM pins are electrically-connected to the modem pins.

    
### Configuration-related Causes
1. Read the modem documentation to see how to disable the SIM detection pin.  If the modem supports **SIM hot-swapping** feature, consider disabling the feature.  More info on [Modem SIM detection pin](https://github.com/Infineon/optiga-connect-iot/wiki/Modem-SIM-detection-pin).

2. If the modem has support for more than 1 SIM, verify that the eSIM is the **active** SIM.  To specify the active SIM, a proprietary AT command may need to be sent.  Refer to the modem AT Command Guide.

3. If the modem has an integrated SIM, verify that the eSIM is not assigned to the same 'slot' as the integrated SIM.


## Modem is unable to attach to the network

1. Verify that the eSIM EID has been registered with TATA.  If you have an account on [TATA MOVE](https://portal.move.tatacommunications.com/), enter the EID in the search field of the **Connections Inventory** menu and see if it can be found.  

2. Verify that the eSIM subscription has not been terminated.  [TATA MOVE](https://portal.move.tatacommunications.com/) **Connections Inventory** menu can be used to show active and terminated eSIM EIDs.  
![image](https://github.com/Infineon/optiga-connect-iot/assets/153075140/6bf58920-b32b-4af5-b245-f8fc525a864c)

3. Verify that the eSIM has data credit available.  
![image](https://github.com/Infineon/optiga-connect-iot/assets/153075140/8b49ecf9-185b-41a5-94b2-d5a7dcffa7f7)

4. Verify that the application has set the APN **move.dataxs.mobi** using **AT+CGDCONT** command.  More info on [Modem configuration steps](https://github.com/Infineon/optiga-connect-iot/wiki/Modem-configuration-steps).

5. If your application requires IPv6, contact your TATA representative to get the IPv6 package.  


## Modem is unable to send and receive SMS

1. Contact your TATA representative for the SMS-add on package.  

2. Verify that the eSIM has SMS credit available.  


## Modem is unable to perform Remote SIM Provisioning (RSP) e.g. download a profile  

1. Check whether the modem is listed in the [Modem Compatibility List](https://github.com/Infineon/optiga-connect-iot/wiki/Modem-compatibility-list).

2. If the modem is not listed, contact Infineon Technical Support or an Infineon distributor.

3. To learn more about modem requirements to support RSP, refer to the **System Integration** chapter in the eSIM [Datasheet](https://www.infineon.com/cms/en/product/security-smart-card-solutions/optiga-embedded-security-solutions/optiga-connect/optiga-connect-iot/).

