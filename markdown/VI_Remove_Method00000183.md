# Remove Method

### Description

The **Remove** method removes the specified **ColorScheme** object from
the **ColorSchemes** collection. The **ColorScheme** object to remove is
specified by its index within the collection.

### Syntax

object.**Remove(*index*)**

### Elements

**object**

Required. The **ColorSchemes** object.

**index**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The index number of the **ColorScheme** object to
remove.

### Remarks

The **Remove** method only removes the **ColorScheme** object from the
**ColorSchemes** collection. The **ColorScheme** object is still
available providing that its variable has not been set to \'nothing\'
and it is still in scope.
