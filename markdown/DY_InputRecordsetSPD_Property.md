# InputRecordset Property

### Description

The **InputRecordset** property is a **GRecordset** object that can be
used by the style definition control for an attribute-based symbology
definition.

### Syntax

Set Object.**InputRecordset** = objRS\
Set objRS = Object.**InputRecordset**

### Elements

**object**

Required. The **StylePropertiesDialog** object.

### DataType

Read-write **GRecordset**

### Remarks

Setting this property before calling the **Show** method is optional. If
this property is not set, the user will not be able to define
attribute-based symbology in the **Style Properties** dialog boxes that
are invoked from **SelectStyle** dialog box.
