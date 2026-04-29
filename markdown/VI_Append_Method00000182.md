# Append Method

### Description

The **Append** method adds a **ColorScheme** object to the end of
**ColorSchemes** collection. The **ColorScheme** object being appended
must be created and defined before the **Append** method is used.
Therefore, before the **ColorScheme** object is appended to the
collection, it must have a name, an array of color Long values, and a
type.

### Syntax

object.**Append(*ColorScheme*)**

### Elements

**object**

Required. The **ColorSchemes** object.

**ColorScheme**

***I/O***: Input ***R/O:*** Required ***DataType:*** ColorScheme object\
***Description:*** The **ColorScheme** object to add to the
**ColorSchemes** collection.

### Remarks

Before appending the **ColorScheme** object, the **Append** method
verifies that the name of the new **ColorScheme** object is unique
within the collection. If an identical name is found in the collection,
this method returns an error.
