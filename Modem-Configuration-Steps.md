## For IPv4 network:
The application must set the modem APN as "**move.dataxs.mobi**" using the **AT+CGDCONT** command.

## For IPv6 network:
A customized APN must be used.  Contact your TATA representative to get it.


## Typical steps to configure the modem
 
`Verify that the eSIM is detected by the modem`  
AT+CPIN?  
&nbsp;&nbsp;&nbsp;&nbsp;+CPIN: READY  
&nbsp;&nbsp;&nbsp;&nbsp;OK  

`Verify the modem has good antenna signal strength`  
AT+CSQ  
&nbsp;&nbsp;&nbsp;&nbsp;+CSQ: 31,2  
&nbsp;&nbsp;&nbsp;&nbsp;OK  
 
`Set the APN`  
AT+CGDCONT=1,"IP","move.dataxs.mobi"  
&nbsp;&nbsp;&nbsp;&nbsp;OK  

`Verify that the APN is set`  
AT+CGDCONT?  
&nbsp;&nbsp;&nbsp;&nbsp;+CGDCONT: 1,"IP","move.dataxs.mobi","0.0.0.0",0,0,0,0  
&nbsp;&nbsp;&nbsp;&nbsp;OK  
 
`Read the network mode, operator name and technology`  
AT+COPS?  
&nbsp;&nbsp;&nbsp;&nbsp;+COPS: 0,0,"JIO 4G",7  
&nbsp;&nbsp;&nbsp;&nbsp;OK  
 
`Read the cellular (SMS) network registration status`  
AT+CREG?  
&nbsp;&nbsp;&nbsp;&nbsp;+CREG: 0,5  
&nbsp;&nbsp;&nbsp;&nbsp;OK  
 
`Read the GPRS network registration status`  
AT+CGREG?  
&nbsp;&nbsp;&nbsp;&nbsp;+CGREG: 0,5  
&nbsp;&nbsp;&nbsp;&nbsp;OK  
    
`Read the LTE network registration status`  
AT+CEREG?  
&nbsp;&nbsp;&nbsp;&nbsp;+CEREG: 0,5  
&nbsp;&nbsp;&nbsp;&nbsp;OK  
    
`Read the IP address`  
AT+CGPADDR=1  
&nbsp;&nbsp;&nbsp;&nbsp;+CGPADDR: 1,"192.168.210.192"  
&nbsp;&nbsp;&nbsp;&nbsp;OK  

`If the modem has been assigned an IPv4 address, the application can proceed to consume data.`

`If your application requires the 'Short Messaging Service' (SMS), contact your TATA representative to get the 'SMS Add-on' package.`

