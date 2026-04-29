# SetPositionalTolerance Method

### Description

The **SetPositionalTolerance** method allows a user to set the current
value for positional tolerance that is used in determining how close to
zero a double precision floating point value must be before it is
considered equal to zero.

### Syntax

SetPositionalTolerance **(*tolerance*)**

### Elements

**tolerance**

***I/O***: Input ***R/O:*** Required ***DataType:*** double\
***Description***: This is the value of the tolerance that is set.

### Remarks

The **PositionalTolerance** value is used by many functions to compare
two values. Two points are considered to be the same if they are within
the positional tolerance.
