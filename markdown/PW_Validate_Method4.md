# Validate Method

### Description

The **Validate** method validates that the data associated to this rule
is valid, and, if not, returns a set of reasons why it is not valid.

### Syntax

object.**Validate(*pReasons, bInIsValid*)**

### Elements

**object**

Required. The **GRule** interface.

**pReasons**

***I/O***: Input/Output ***R/O***: Required ***DataType***: Variant\
***Description***: If validation fails, this argument contains a string
that describes the reason for failure. If a string already exists as
input, a new string is appended.

**bInIsValid**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: True or False depending on whether or not the rule
passed.

### Remarks
