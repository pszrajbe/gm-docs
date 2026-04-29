# InputRecordset Property

### Description

The **InputRecordset** property contains the Recordset object that can
be used by the style definition control for defining attribute-based
symbology.

### Syntax

Set Object.**InputRecordset** = objRS\
Set objRS = Object.**InputRecordset**

### Elements

**object**

Required. The **SelectStyleDialog** object.

### DataType

Read-write **GRecordset**

### Remarks

Setting this property before calling the **Show** method is optional. If
this property is not set, the user will not be able to define
attribute-based symbology in the **Style Properties** dialog boxes that
are invoked from **Select Style** dialog box.
