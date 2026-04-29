# Flag Property

### Description

The **Flag** property sets or gets the menu-item type. This type can be
pull-down, pull-right, or standard. The **Flag** property accepts a Long
value or constant name corresponding to a **MenuType** constant. The
property returns the Long value for the **MenuItem** object\'s currently
assigned menu item type. Select the **Constant** button for a list of
acceptable constants.

### Syntax

object.**Flag**

### Elements

**object**

Required. The **MenuItem** object.

### DataType

Read-write Long

### Remarks

Valid settings for the **Flag** property depend on and affect the other
**MenuItem** properties. The following lists the dependencies and
effects by menu item type:

**Pull-down** (*gmmtPullDown*)

A pull-down **MenuItem** object is only valid if the
**MenuItem**.**Level** property is 0. Otherwise an error results when
the menu is updated. Furthermore, for items to appear in a pull-down
list, they must be at level-1 entries and must occur before the next
level-0 entry.

The **CommandId** property for a pull-down menu item must be set to -1.

**Pull-right** (*gmmtPullRight*)

Subordinate entries must be one level lower than the pull-right menu
item. For example, if the pull-right menu item\'s level is 1, menu items
in the pull-right list must each be level 2. A pull-right menu item
accepts another pull-right menu item provided that the level of the
subordinate pull-right menu item level is one less than the preceding
pull-right menu item.

------------------------------------------------------------------------

**Note:** To end a pull-right sequence, set the level of the next menu
item to the same level as the pull-right menu item.

------------------------------------------------------------------------

**Standard** (*gmmtStandard*)

A standard menu item typically invokes a command and is usually part of
a drop-down list. For example, a list of standard menu items may follow
a top-level (0), pull-down menu item. This provides a list of commands.
A standard menu item also follows a pull-right menu item. In both cases,
pull-down and pull-right, the standard menu item is one level lower than
the pull-down or pull-right menu item.

------------------------------------------------------------------------

**Note:** A standard menu item can be at the top-level (level=0).
However, any menu items between it and the next level-0 menu item (or
the end of the collection) are not visible in the menu.

------------------------------------------------------------------------

If a menu item separator is desired, set the **Flag** property to 3
(*gmmtStandard*), the **CommandId** to 0, the **Level** property to 1,
and the **Name** property to null (\"\"). If the separator is to appear
on a pull-right menu, the level should be the same as the other items on
the pull-right.
