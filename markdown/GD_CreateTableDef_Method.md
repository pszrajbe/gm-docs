# CreateTableDef Method

### Description

The **CreateTableDef** method creates a new **GTabledef** object.

### Syntax

object.**CreateTableDef(*name*)**

### Elements

**object**

Required. The **GDatabase** object.

**name**

***I/O***: Input ***R/O:*** Required ***DataType:*** String\
***Description:*** A unique name for the table definition. Refer to the
[**Name**](GD_Name_Property.htm) property for further information on
table definition names.

### Return Value

***DataType:*** GTableDef object\
***Description:*** A new **GTableDef** object.

### Remarks

After the creating and defining a new **GTableDef** object, the
**GTableDefs.Append** method must be used to include the new table
definition in the collection.

The **GTableDef** object can only be appended to the **GTableDefs**
collection owned by the **GDatabase** object from which the
**CreateTableDef** method was called.
