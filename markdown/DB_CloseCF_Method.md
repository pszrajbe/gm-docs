# Close Method

### Description

The **Close** method closes the function.

### Syntax

object.**Close( )**

### Elements

**object**

Required. The **IGMCustomFunctionPackage** interface.

### Remarks

This method closes the function in the package. The purpose of the
**Close** method is to clear internal variables when the function will
no longer be used, for example, when the pipe is done with bulk
evaluation. The function does not need to close parameters; parameters
are closed by the functional attribute system automatically.
