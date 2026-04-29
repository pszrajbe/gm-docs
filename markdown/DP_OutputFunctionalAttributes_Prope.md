# OutputFunctionalAttributes Property

### Description

The **OutputFunctionalAttributes** property sets or gets the collection
of functional attribute definitions that are to be added to the output
recordset.

### Syntax

object.**OutputFunctionalAttributes**

### Elements

**object**

Required. The **FunctionalAttributesPipe** object.

### DataType

Read-only FunctionalAttributes object

### Remarks

Although the property itself is read-only, the collection object is
read/write. It is by default empty (zero items in the collection). Each
functional attribute added to the collection will be manifest as an
output field in the OutputRecordset.
