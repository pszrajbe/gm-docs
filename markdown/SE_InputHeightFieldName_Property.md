# InputHeightFieldName Property

### Description

The **InputHeight** property sets or gets the field name in the input
recordset containing the Height coordinate value. This input field can
be of [Type](ms-its:GRHGDO.chm::/GD_Type_Property00000095.htm)
***gdbText***, ***gdbInteger***, ***gdbLong***, ***gdbSingle***, or
***gdbDouble***.

### Syntax

object.**InputHeightFieldName**

### Elements

**object**

Required. The **CoordGeocodePipe** object.

### DataType

Read-Write String

### Remarks

Setting the **InputHeight** property is optional. If it is not
specified, the Z coordinate of the output oriented point geometries is
zero.
