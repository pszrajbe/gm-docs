# Value Property

### Description

The **Value** property returns a single output value for the
**FunctionParameter**.

### Syntax

object.**Value**

### Elements

**object**

Required. The **FunctionParameter** object.

### DataType

Read-Only Variant

### Remarks

This property provides an evaluation of the expression for the given
input values, and then it returns a single value. If the next value is
required to be returned (such as for an expression which generates
multiple values), the method **MoveNext** should be used.

/
