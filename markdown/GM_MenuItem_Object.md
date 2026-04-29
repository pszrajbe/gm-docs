# MenuItem Object

### Description

The **MenuItem** object represents a single entry in a menu. The
properties for the **MenuItem** object define the characteristics of the
menu entry (level, type, command to invoke, and so forth). Properties
for the **MenuItem** object provide the following information and
controls:

- Specify the menu item type. This type could be a pull-down,
  pull-right, or so forth.
- Specify the command to invoke when the menu entry is selected (if an
  applicable menu entry type). The command is specified by its command
  identification number.
- Specify the name to appear in the menu.
- Set the level of the entry.
- Return a pointer to the **Application** object and to the parent
  object.

A new entry is made by adding a **MenuItem** object to the **MenuItems**
collection and then updating the menu in memory.

### Remarks

The properties required to define a valid **MenuItem** object depend on
the level and menu item type. For example, a **MenuItem** object can
only be a pull-down type if its level is 0 (top level). Also, a command
cannot be bound to a pull-down or pull-right menu item type. Refer to
the individual property topics for their limitations.
