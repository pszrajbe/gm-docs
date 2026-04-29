# CreateLayoutWindow Method

### Description

The **CreateLayoutWindow** method will create, show, and activate the
layout window.

### Syntax

object.**CreateLayoutWindow()**

### Elements

**object**

Required. The **Document** object.

### Remarks

The result will be the same as if the user selected the layout window
menu item for the first time in a new workspace. That is, the DraftView
control will be created and initialized and the layout window will be
displayed. If the layout window already exists (even if it is hidden),
this method will throw an exception.
