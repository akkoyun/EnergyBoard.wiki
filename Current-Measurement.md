### Request Command  
When we want to read current from MAX78630 we send 7byte long request data. First of all we firstly send communication data (header, 0xAA for selected MAX78630 address). Then we send total byte count to send to Max. Then we send requested command data, in this data we determine the requested data (byte 4 and 5) and requested byte count (byte 6). After sending these data we send a mod 256 Checksum correction data (byte 7)
  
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
**Phase 1 RMS Current** (I1)
  
| Byte 1 | Byte 2 | Byte 3 | Byte 4 | Byte 5 | Byte 6 | Byte 7 |
|--------|--------|--------|--------|--------|--------|--------|
| 0xAA   | 0x07   | 0xA3   | 0xD5   | 0x00   | 0xE3   | 0xF4   |
| 170    | 7      | 163    | 213    | 0      | 227    | 244    |
  
  
**Phase 2 RMS Current** (I2)
  
| Byte 1 | Byte 2 | Byte 3 | Byte 4 | Byte 5 | Byte 6 | Byte 7 |
|--------|--------|--------|--------|--------|--------|--------|
| 0xAA   | 0x07   | 0xA3   | 0xD8   | 0x00   | 0xE3   | 0xF1   |
| 170    | 7      | 163    | 216    | 0      | 227    | 241    |
  
  
**Phase 3 RMS Current** (I3)
  
| Byte 1 | Byte 2 | Byte 3 | Byte 4 | Byte 5 | Byte 6 | Byte 7 |
|--------|--------|--------|--------|--------|--------|--------|
| 0xAA   | 0x07   | 0xA3   | 0xDB   | 0x00   | 0xE3   | 0xEE   |
| 170    | 7      | 163    | 219    | 0      | 227    | 238    |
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
  
Finaly we calculate the Current data with multiplying the raw data with IScale.  
  
Voltage = RAW Data x IScale