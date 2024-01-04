# SIM Card & Modem

![image](https://github.com/Infineon/optiga-connect-iot/assets/153075140/63277ab4-9411-4692-89a0-46b28e32675e)

When a SIM card is inserted into a card slot, it actuates a lever which enables the modem SIM Presence pin to detect the SIM card.

# eSIM & Modem

![image](https://github.com/Infineon/optiga-connect-iot/assets/153075140/8c5d585c-5f47-4bb1-9dbd-14d49595e438)

However, a PCB-soldered eSIM does not require presence detection because the eSIM is always present.

Therefore, we recommend your design should disable the use of the SIM detection pin. Refer to the modem **Hardware Design Guide** and **AT Command Guide** on how to do this.


# Disable the Hot-Swap SIM feature on a Telit Modem
If a Telit modem is unable to detect the eSIM, try disabling the **hot-swap SIM feature**.  

`Check whether hot-swap is currently enabled or not`  
AT#HSEN?  
&nbsp;&nbsp;&nbsp;&nbsp;#HSEN: 1,0  `Hot-swap is enabled for SIM slot 0`  
&nbsp;&nbsp;&nbsp;&nbsp;OK  

`Read the detection mode of the configured SIMIN pin`  
AT#SIMINCFG?  
&nbsp;&nbsp;&nbsp;&nbsp;#SIMINCFG: 1,0  
&nbsp;&nbsp;&nbsp;&nbsp;OK  

`Disable the hot-swap SIM feature`  
AT#HSEN=0,0  
&nbsp;&nbsp;&nbsp;&nbsp;OK  

`Reboot the modem for new setting to take effect`  
AT#REBOOT  
&nbsp;&nbsp;&nbsp;&nbsp;OK  

`Verify that the modem can now detect the eSIM`  
AT+CPIN?  
&nbsp;&nbsp;&nbsp;&nbsp;+CPIN: READY  
&nbsp;&nbsp;&nbsp;&nbsp;OK  
