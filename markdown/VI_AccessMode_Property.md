# AccessMode Property

### Description

The **AccessMode** property provides a means for setting and getting how
the user of the collection can access the collection.

### Syntax

object.**AccessMode**

### Elements

**object**

Required. The **LegendEntries** object.

### DataType

Read-write LegendEntriesAccess Constants

### Remarks

The possible values for the collection are as follows:

- gmlesaReadWrite = 1
- gmlesaReadOnly = 2
- gmlesaRestricted = 3

If the property is *gmlesaReadWrite*, the user of the collection can
perform all operations. If the property is set to *gmlesaRestricted*,
the append and remove methods will fail. If the property is set to
*gmlesaReadOnly*, the append, remove, and move methods will fail.
