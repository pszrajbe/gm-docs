# Name Property

### Description

The **Name** property sets or returns a string value, which is the name
of the legend entry.

### Syntax

object.**Name**

### Elements

**object**

Required. The **LegendEntry** object.

### DataType

Read-Write String

### Remarks

If the legend entry is a part of a legend entries collection and the
property is being set, the name supplied must be unique within the
collection. If not, the property throws an exception.
