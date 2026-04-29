# GetExtension Method

### Description

The **GetExtension** method returns an **Extension** object.

### Syntax

object.**GetExtension(*Name*)**

### Elements

**object**

Required. The **GDatabase**, **GField**, **GRecordset**, or
**GTableDef** object.

For more information, see [Extensions & Extended
Properties](GD_extensions&extendedprops.htm).

**Name**

***I/O***: Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name of the extension object to retrieve.

### Remarks

The **GetExtension** method can only be used for **GRecordset** objects
that were created through an originating pipe.
