# Locatable Property

### Description

The **Locatable** property indicates whether or not the data in the
input recordset/geometry field is locatable.

### Syntax

object.**Locatable**

### Elements

**object**

Required. The **LegendEntry** object.

### DataType

Read-Write Boolean

### Remarks

The property does not have an effect on any of the legend entries
underneath it. For example, if the **Locatable** property is turned off
for this legend entry, all sub-legend entries will be asked to see if
they can locate an object.
