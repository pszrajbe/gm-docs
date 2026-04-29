# CreateIndex Method

### Description

The **CreateIndex** method creates a new **GIndex** object.

### Syntax

object.**CreateIndex(*Name*)**

### Elements

**object**

Required. The **GTableDef** object.

**Name**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** A unique name for the index. Refer to the
[**Name**](GD_Name_Property.htm) property for further information on
index names.

### Return Value

***DataType:*** Object\
***Description:*** A **GIndex** object.

### Remarks

The index is defined by setting its properties. To make the index
available to a recordset, use the **Append** method to add the
**GIndex** object to the table definition\'s **GIndexes** collection,
and then close and reopen the recordset (if currently open).
