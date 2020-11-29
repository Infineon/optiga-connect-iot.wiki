As the name Subscriber Identity Module (SIM) implies, a SIM card holds the identity of the subscriber, which enables users
to be registered to the telecommunication network of a Mobile Networt Operator (MNO).<br> 
In addition to<br>
* Identification<br>

and<br>
* Authentication<br>

the SIM card can also store the subscriber’s information on<br>

* contacts
* messages
* calls
* location

and other subscriber-specific data.

## The components of a SIM card include

* a central processor unit (CPU) 
* an operating system (OS) 
* with electronically erasable programmable read-only memory (EEPROM)
* Random Access Memory (RAM) that controls the program execution flow 
* a Read- Only Memory (ROM) which controls the operating system workflow, user authentication, data encryption algorithm, and other applications.<br>

## SIM card file system

The SIM card file system is organized in a hierarchal tree structure and
resides in the EEPROM for storing data such as names and phone number entries, text messages, and network service settings.

The anatomy of the file system—as demonstrated in Figure 1—includes three types of files: <br>

* Master File (MF)
* Dedicated Files (DF)
* Elementary Files (EF)<br>
 
The Master File is the root of the file system.<br> 
Dedicated files are the child directories of the master files
such as the DF (DCS1800) and DF (GSM), which contain network-related information, and DF (Telecom), which holds service/carrier- related information. <br>
Furthermore, elementary files contain the actual data in various types,
structured as either a sequence of data bytes, a sequence of fixed-size records, or a fixed set of fixed-size records used cyclically. It is important to note that all the files have headers, but only EFs contain data