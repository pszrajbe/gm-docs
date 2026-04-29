# LegendEntries Property

### Description

The **LegendEntries** property extends the methods and properties of the
**LegendEntries** collection object to the **Legend** object.

### Syntax

object.**LegendEntries**

### Elements

**object**

Required. The **Legend** object.

### DataType

Read-only **LegendEntries** object

### Remarks

The underlying collection that it uses for collection operations is the
**DisplayEntries** collection. So, in effect, this is the same
collection as the **DisplayEntries** collection with two exceptions: in
the **Append** and **Remove** methods, which also append and remove the
specified legend entry to and from the **GroupEntries** collection.
