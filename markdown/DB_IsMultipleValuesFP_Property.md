# IsMultipleValues Property

### Description

The **IsMultipleValues** property indicates whether the
**FunctionParameter** yields a single value or multiple values.

### Syntax

object.**IsMultipleValues**

### Elements

**object**

Required. The **FunctionParameter** interface.

### DataType

Read-Only Boolean

### Remarks

This property is used for determining the category of output. For most
expressions, this property is False because most functions generate only
a single value for output. Example single fucntions are ABS, SIN, MAX,
MIN, CORREL, and so forth.

Multiple values are created only by functions that create several output
values from one or more input values, which are referred to as an
expansion functions. Examples of expansion functions are POINTS or LINE.
