# Persistence Property

### Description

The **Persistence** property sets and gets whether the dockable control
window should be persisted and, if so, where they should persist.

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**Persistence**

### Elements

**object**

Required. The **DockableControl** object.

### DataType

Read-Write Long

### Remarks

The property is meaningful only to objects in the dockable controls
collection. Clients will be responsible to persist any control specific
information if they want to. The \"Save in Document\" capability is not
supported in Version 2.
