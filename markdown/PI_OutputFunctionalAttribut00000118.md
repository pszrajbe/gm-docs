# OutputFunctionalAttributes Property

### Description

The **OutputFunctionalAttributes** property sets or gets the collection
of functional attribute definitions which are to be added to the output
recordset.

### Syntax

object.**OutputFunctionalAttributes**

### Elements

**object**

Required. The **AggregationPipe** object.

### DataType

Read-Only **FunctionalAttributes** object

### Remarks

Although the property itself is read-only, the collection object is
read-write. It is by default empty (zero items in the collection). Each
functional attribute added to the collection will manifest as an output
field in the OutputRecordset. At least one functional attribute must be
output.
