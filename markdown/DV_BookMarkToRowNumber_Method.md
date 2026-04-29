# BookMarkToRowNumber Method

### Description

The **BookMarkToRowNumber** method returns the row number in the
**GMDataview** object for the specified record identification number.
The record identification number is the record\'s position within the
active **GRecordset** object.

### Syntax

object.**BookMarkToRowNumber(*recordid, row*)**

### Elements

**object**

Required. The **GMDataview** object.

**recordid**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** The record position within the active **GRecordset**
object.

**row**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Long\
***Description:*** The row number in the **GMDataview** object
corresponding to the specified record identification number.

### Remarks

The **Bookmark** property of the **GRecordset** object assigned to the
**GMDataview** object can provide the identification number of the
current record.
