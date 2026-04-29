# CommandID Property

### Description

The **CommandID** property returns the unique command identification
number for an **Accelerator**, **Command**, **MenuItem**, or
**ToolBarButton** object. For **Accelerator** and **MenuItem** objects,
the **CommandID** property can be set.

Typically, the **CommandID** property is read from the **Command**
object and assigned to an **Accelerator** or a **MenuItem** object\'s
**CommandID** property. This is to create a keyboard accelerator or a
menu entry, respectively, for the command. For toolbars, the
**CommandID** value is passed to the **Add** method on the
**ToolBarButtons** collection to create a new button.

### Syntax

object.**CommandID**

### Elements

**object**

Required. The **Accelerator**, **Command**, **MenuItem**, or
**ToolBarButton** object.

### DataType

Read-write Long for **Accelerator** or **MenuItem** object

Read-only Long for **Command** or **ToolBarButton** object

### Remarks

Assigning the **CommandID** property to a **MenuItem** object depends on
the object\'s level and type. The following restriction applies for
assigning the **CommandID** to **MenuItem** objects:

If the menu type is pull-down or pull-right, do not assign a value to
the **CommandID** property.
