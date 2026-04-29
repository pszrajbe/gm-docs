# Add Method

### Description

The **Add** method creates a **StyleProperty** object and adds it into
the collection with the specified name. The **StyleProperty** object is
appended to the end of the collection.

### Syntax

object.**Add(*bstrName*)**

### Elements

**object**

Required. The **StyleProperties** object.

**bstrName**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***:

### Return Value

***DataType***: **StyleProperty**\
***Description***:

### Remarks

The specified name must be unique. If the name is not unique, an
exception is raised and no object is created. If the name is unique, the
method creates a new **StyleProperty** object, sets the name, and
appends it to the collection.
