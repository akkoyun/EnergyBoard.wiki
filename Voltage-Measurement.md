### Request Command  
When we want to read voltage from MAX78630 we send 7byte long request data. First of all we firstly send communication data (header, 0xAA for selected MAX78630 address). Then we send total byte count to send to Max. Then we send requested command data, in this data we determine the requested data (byte 4 and 5) and requested byte count (byte 6). After sending these data we send a mod 256 Checksum correction data (byte 7)
  
***
**Data Structure**
  
| ID     | Name			    | Description		|
|--------|--------------------------|---------------------------|
| Byte 1 | Header 		    | 0xAA 			|
| Byte 2 | Total Sended Byte Count  | 7 Byte 			|
| Byte 3 | Command Byte Count       | 0xA3: Send 2 Command Byte |
| Byte 4 | Command Byte 1 	    | ?				|
| Byte 5 | Command Byte 2           | ?				|
| Byte 6 | Requested Byte 	    | 0xE3: Request 3 Byte	|
| Byte 7 | Checksum Correction	    | MOD 256    		|
  
***
**Phase 1 RMS Voltage** (V1)
  
| Byte 1 | Byte 2 | Byte 3 | Byte 4 | Byte 5 | Byte 6 | Byte 7 |
|--------|--------|--------|--------|--------|--------|--------|
| 0xAA   | 0x07   | 0xA3   | 0x90   | 0x00   | 0xE3   | 0x39   |
| 170    | 7      | 163    | 144    | 0      | 227    | 57     |
  
  
**Phase 2 RMS Voltage** (V2)
  
| Byte 1 | Byte 2 | Byte 3 | Byte 4 | Byte 5 | Byte 6 | Byte 7 |
|--------|--------|--------|--------|--------|--------|--------|
| 0xAA   | 0x07   | 0xA3   | 0x93   | 0x00   | 0xE3   | 0x36   |
| 170    | 7      | 163    | 147    | 0      | 227    | 54     |
  
  
**Phase 3 RMS Voltage** (V3)
  
| Byte 1 | Byte 2 | Byte 3 | Byte 4 | Byte 5 | Byte 6 | Byte 7 |
|--------|--------|--------|--------|--------|--------|--------|
| 0xAA   | 0x07   | 0xA3   | 0x96   | 0x00   | 0xE3   | 0x33   |
| 170    | 7      | 163    | 150    | 0      | 227    | 51     |
***
  
### Answer  
The recieved data is 6 byte long data packege, RAW data is 3 byte long as we set sended command (byte 6)  
  
| ID     | Name			    | Description		|
|--------|--------------------------|---------------------------|
| Byte 1 | Header 		    | 0xAA 			|
| Byte 2 | Total Recieved Byte Count| 6 Byte 			|
| Byte 3 | Recieved Data 1          | ?                         |
| Byte 4 | Recieved Data 2	    | ?				|
| Byte 5 | Recieved Data 3          | ?				|
| Byte 6 | Checksum Correction	    | MOD 256    		|
  
Raw Data = (Byte 3) + (Byte 4 x 256) + (Byte 5 x 65536)
  
Finaly we calculate the Voltage data with multiplying the raw data with VScale.  
  
Voltage = RAW Data x VScale  
  
***
##Example

Request : `AA 07 A3 90 00 E3 39`  
Answer : `AA 06 15 B8 2C 57`

Byte 2 = `0x15` : `21` (Dec)  
Byte 3 = `0xB8` : `184` (Dec)  
Byte 4 = `0x2C` : `44` (Dec)  

Raw Data =  
`(Byte 2) + (Byte 3 x 256) + (Byte 4 x 65536)`  
`21 + 47.104 + 2.883.584 = 2.930.709`

Data
`2.930.709 x 0.0000793945940258412 = 2,32682451e21`

Sample Voltage is `232,682451 V`