# MoveNext Method

### Description

The **MoveNext** method moves the current position to the next value in
the output set of values.

### Syntax

object.**MoveNext()**

### Elements

**object**

Required. The **IGMCustomFunctionPackage** interface.

### Remarks

This method can be used for functions that support single and multiple
values.

For functions supporting multiple values, this method is used for
iterating through all output values.

For functions supporting a single value, this method allows the
calculation of the following types of expressions: MAX(ABS(Price)),
where price is multiple values, and the function ABS is a single
function evaluating the absolute value for each price; then the function
MAX evaluates the maximum value from the multiple single values.
