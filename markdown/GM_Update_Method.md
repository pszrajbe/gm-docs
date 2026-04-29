# Update Method

### Description

For the **Accelerators** object, the **Update** method rewrites the
customized accelerator table stored in the registry. The updated table
reflects the keyboard accelerator bindings currently defined by the
**Accelerators** collection.

For the **MenuBar** object, the **Update** method updates the customized
menu stored in the registry. The menu reflects the menu items currently
defined by the **MenuBar.MenuItems** collection. After an update, the
customized menu is available whenever the application reloads the
applicable menu bar (Map View, Data View, or no document).

### Syntax

object.**Update**

### Elements

**object**

Required. The **Accelerators** or **MenuBar** object.

### Remarks

Resetting the **Accelerators** object loads the original accelerator
bindings into the accelerator table and destroys the customized
accelerators. Likewise, resetting the **MenuBar** object returns the
original menu items for the **MenuBar** object and destroys the
customized menu.
