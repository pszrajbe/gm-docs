# EOF Property

### Description

The **EOF** property indicates whether the current position is after the
last item in a value collection.

### Syntax

object.**EOF**

### Elements

**object**

Required. The **IGMCustomFunctionPackage** interface.

### DataType

Read-Only Boolean

### Remarks

The default value is False. The value is True when the current position
is after the last value. This property is used when the
**IsMultipleValues** property is True.

If the **IsMultipleValues** property is False, the value of this
property depends on the definition of the function and on the
parameters. For example, ABS, COS, and other scalar functions return EOF
from their parameters because these functions are not aggregation
functions and do not provide any aggregation.

But the function MERGE always returns False because this function always
aggregates multiple values into one.
