# DisplayCopy Method

### Description

The **DisplayCopy** method copies the legend entry in the typical
fashion if the legend entry is a leaf legend entry. If the legend entry
is not a leaf legend entry, the **DisplayCopy** method copies the
current object and traverses the **DisplayEntries** collection, copying
those components, but not copying the components of the **GroupEntries**
collection.

### Syntax

object.**DisplayCopy( )**

### Elements

**object**

Required. The **LegendEntry** object.

### Return Value

***DataType***: **LegendEntry** object\
***Description***:
