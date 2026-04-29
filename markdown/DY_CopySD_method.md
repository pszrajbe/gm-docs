# Copy Method

### Description

The **Copy** method creates a new **StyleDefinition** object, which is a
copy of the contents of the original **StyleDefinition** object.

### Syntax

object.**Copy ( )**

### Elements

**object**

Required. The **StyleDefinition** object.

### Return Value

***DataType***: StyleDefinition\
***Description***:

### Remarks

Copying does not maintain references back to the original objects. Copy
traverses the hierarchy to copy all *sub* style definitions and *sub*
style properties.
