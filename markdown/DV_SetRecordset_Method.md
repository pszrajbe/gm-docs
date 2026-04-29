# SetRecordset Method

### Description

The **SetRecordset** method specifies the recordset to display in the
**GMDataview** object and the name to appear in its caption bar.

### Syntax

object.**SetRecordset(*database*, *captionName, recordset*)**

### Elements

**object**

Required. The **GMDataview** object.

**database**

***I/O:*** Input ***R/O:*** Required ***DataType:*** GDatabase object\
***Description:*** The **GDatabase** object supplying the recordset.

**captionName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name to display in the caption bar.

**recordset**

***I/O:*** Input ***R/O:*** Required ***DataType:*** GRecordset object\
***Description:*** The **GRecordset** object containing the data to
display.

### Remarks

Typically, the caption name is for a feature name derived from the
recordset.
