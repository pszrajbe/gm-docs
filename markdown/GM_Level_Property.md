# Level Property

### Description

The **Level** property sets or gets the level within the menu hierarchy
for a **MenuItem** object.

### Syntax

object.**Level**

### Elements

**object**

Required. The **MenuItem** object.

### DataType

Read-write Long

### Remarks

A **MenuItem** object\'s level affects how and if it appears in the
menu. A level of 0 defines the menu entry represented by the
**MenuItem** object as the start of a new list of related commands. This
entry appears on the menu bar and is typically a pull-down menu item.
For example, File, Help, Data, and so forth, are usually level 0
headings.

For a menu entry to be visible (therefore, accessible) in the menu,
there must be a succession of **MenuItem** objects. This succession must
start at level 0 and proceed sequentially down to the level defined for
the **MenuItem** object being defined. For example, if the new object\'s
level is 3, it must be preceded by a level 2, a level 1, and a level 0
**MenuItem** object. Also, in order to move down a level in a menu, a
pull-right **MenuItem** object must exist. Otherwise, the items defined
at the lower levels are not visible.

The **MenuItem** objects at a higher level than the new **MenuItem**
object do not have to immediately precede the new **MenuItem** object.
However, there cannot be a skip in the hierarchy working from level 0 to
the level of the new object. For example, the levels cannot progress
from 0 to 1 to 3. If this occurs, only the level 1 menu entry is
visible.
