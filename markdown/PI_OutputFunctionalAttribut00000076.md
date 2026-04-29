# OutputFunctionalAttributes Property

### Description

The **OutputFunctionalAttributes** property sets or gets the collection
of functional attribute definitions which are to be added to the output
recordset.

### Syntax

object.**OutputFunctionalAttributes**

### Elements

**object**

Required. The **MergePipe** object.

### DataType

Read-only **FunctionalAttributes** object

### Remarks

Although the property itself is read-only, the collection object is
read/write. It is by default empty (zero items in the collection). Each
functional attribute added to the collection will manifest as an output
field in the **OutputRecordset**.

The most common **FunctionalAttribute** for this pipe is likely to be
defined with the "Merge (\<geometry field name\>)" expression to perform
a geometric merge of the same geometry field used in the grouping
operation.

At least one functional attribute must be output.
