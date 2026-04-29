# PreserveInputFieldSequence Property

### Description

The **PreserveInputFieldSequence** property can be used to specify the
sequence of fields to be output. If this property is not set, or if it
is set to False, the geometry fields are output after all attribute
fields of a particular record have been output (that is, the position of
the geometry fields may be different in GML data when compared to the
original dataset). If this property is set to True, the fields are
output in the same sequence as they are in the input recordset.

### Syntax

object.**PreserveInputFieldSequence**

### Elements

**object**

Required. The **ExportToGMLService** object.

### DataType

Read-Write Boolean

### Remarks

This is an optional property. The default value is False.
