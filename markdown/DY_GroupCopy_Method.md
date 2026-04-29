# GroupCopy Method

### Description

The **GroupCopy** method copies the legend entry in the typical fashion
if the legend entry is a leaf legend entry. If the legend entry is not a
leaf legend entry, the **GroupCopy** method copies the current object
and traverses the **GroupEntries** collection, copying those components,
but not copying the components of the **DisplayEntries** collection.

### Syntax

object.**GroupCopy ( )**

### Elements

**object**

Required. The **LegendEntry** object.

### Return Value

***DataType***: **LegendEntry** object\
***Description***:
