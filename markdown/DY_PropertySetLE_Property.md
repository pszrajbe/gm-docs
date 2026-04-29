# PropertySet Property

### Description

The **PropertySet** property returns the **GMProperties** collection
associated with the **LegendEntry** object.

The **GMLegendView** control stores properties that are
legend-entry-specific in the **PropertySet** of the **LegendEntry**
object. See the [list of properties](DY_legendentry_extendedprops.htm)
that **LegendEntry.PropertySet** contains. These properties are
populated and used by the **GMLegendView** control and are available for
use as well by other components.

### Syntax

object.**PropertySet**

### Elements

**object**

Required. The **LegendEntry** object.

### DataType

Read-Only **GMProperties**

### Remarks

The **GMProperties** collection that this property returns is read-only,
meaning that you cannot replace the **PropertySet** with a new
**PropertySet** object. However, you can change the contents of the
**PropertySet**, so the **GMProperties** object itself is considered
read-write. See below for an example of valid and invalid use of this
property.

***Not permitted***: `Set LegendEntry.PropertySet = MyPropertySet`\
\
***Permitted***: `LegendEntry.PropertySet.Append (MyProperty)`
