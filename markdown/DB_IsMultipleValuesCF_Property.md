# IsMultipleValues Property

### Description

The **IsMultipleValues** property indicates whether the custom function
yields a single value or multiple values.

### Syntax

object.**IsMultipleValues**

### Elements

**object**

Required. The **IGMCustomFunctionPackage** interface.

### DataType

Read-Only Boolean

### Remarks

This property is used for determining the type of output (single value
or multiple values). For scalar functions, this property delegates to
the input parameters because scalar functions do not change the number
of results relative to the input parameters. An example scalar function
is ABS.

Another kind of function is an aggregation function, which returns
FALSE. An example of an aggregation function is MIN.

Multiple values are created only by functions that create several output
values from one or more input values, which are referred to as expansion
functions. Examples of expansion functions are POINTS or LINE.
