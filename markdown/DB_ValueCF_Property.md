# Value Property

### Description

The **Value** property returns a single output value for the custom
function.

### Syntax

object.**Value**

### Elements

**object**

Required. The **IGMCustomFunctionPackage** interface.

### DataType

Read-Only Variant

### Remarks

This property provides an evaluation of the active function for input
values retrieved from parameters, and then it returns a single value. If
the next value is required to be returned (such as for an expression
which generates multiple values), the method **MoveNext** should be
used.
