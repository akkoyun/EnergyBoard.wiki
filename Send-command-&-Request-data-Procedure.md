**Description**  
We connecto to __MAX78630__ with UART connection (but also we connect I2C and SPI). MAX78630 is a addressed UART protocol.  
  
When we want to get a measurement from __MAX78630__ (Max), we send a request command to Max. The request command structure is below.  
  
| ID     | Name			    | Description		|
|--------|--------------------------|---------------------------|
| Byte 1 | Header 		    | 0xAA 			|
| Byte 2 | Total Sended Byte Count  | 7 Byte 			|
| Byte 3 | Command Byte Count       | 0xA3: Send 2 Command Byte |
| Byte 4 | Command Byte 1 	    | ?				|
| Byte 5 | Command Byte 2           | ?				|
| Byte 6 | Requested Byte 	    | 0xE3: Request 3 Byte	|
| Byte 7 | Checksum Correction	    | MOD 256    		|
  
Byte 1: This byte is named HEADER byte to connect the MAX78630 IC. This address is fixed to 0xAA  
Byte 2: Total send byte count with the __request command__. This byte is fixed to 0x07 (7) to send command. When sending different command this byte is changed to total byte count.
Byte 3: Total send byte count to send command. In measurement request command this byte is 0xA3 (2 bytes)  
Byte 4 and 5: This bytes are the core bytes of request. In this 2 bytes we determine requested data.  
Byte 6: This byte is requested byte count. 0xE3 is means request 3 byte.  
Byte 7: This byte is Checksum byte for command. (MOD256)  
  
***
**Answer**  
When we send request data command, we receive answer. The recieved answer is 6 byte long data packege, RAW data is 3 byte long as we set sended command (byte 6)  
  
| ID     | Name			    | Description		|
|--------|--------------------------|---------------------------|
| Byte 1 | Header 		    | 0xAA 			|
| Byte 2 | Total Recieved Byte Count| 6 Byte 			|
| Byte 3 | Recieved Data 1          | ?                         |
| Byte 4 | Recieved Data 2	    | ?				|
| Byte 5 | Recieved Data 3          | ?				|
| Byte 6 | Checksum Correction	    | MOD 256    		|
  
Raw Data = (Byte 3) + (Byte 4 x 256) + (Byte 5 x 65536)  
  
***
According the Byte1 we determine the answer type such as;
  
The type of slave packet depends upon the type of command from the master device and the successful execution by the slave device. Standard replies include “Acknowledge” and “Acknowledge with Data”.  
  
|Acknowledge without data.|
|------|
| 0xAD |

|Acknowledge with data|Byte Count|Read Data|Check Sum|
|------|------|----------------|------|
| 0xAA | 0x06 | 0x15 0xB8 0x2C | 0x57 |
  
If no data is expected from the slave or there is a fail code, a single byte reply is sent. If a successfully decoded command is expected to reply with data, the slave sends a packet format similar to the master packet where the header is replaced with a Reply Code and the payload contains the read data.
  
| Reply Code | Definition                            |
|------------|-------------------------------------- |
| 0xAA       | Acknowledge with data                 | 
| 0xAB       | Acknowledge with data (half duplex)   |
| 0xAD       | Acknowledge without data.             | 
| 0xB0       | Negative Acknowledge (NACK).          | 
| 0xBC       | Command not implemented.              | 
| 0xBD       | Checksum failed.                      | 
| 0xBF       | Buffer overflow (or packet too long). | 
