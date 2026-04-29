# EOF Property

### Description

The **EOF** property indicates whether the current position is after the
last item in a value collection.

### Syntax

object.**EOF**

### Elements

**object**

Required. The **FunctionParameter** interface.

### DataType

Read-Only Boolean

### Remarks

The default value is False. The value is True when the current position
is after the last value. This property is used when the
**IsMultipleValues** property is True.

If the **IsMultipleValues** property is False, the value of this
property is always False.
