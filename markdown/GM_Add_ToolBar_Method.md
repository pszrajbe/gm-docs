# Add (ToolBar) Method

### Description

The **Add** method creates a **ToolBar** object with the specified name
and adds it to the **ToolBars** collection. The name must be unique.
Optionally, an initial docking position may be specified at which to
dock the toolbar in the application window. If omitted, the new toolbar
will be floating.

### Syntax

object.**Add(*bstrName*, *vInitialDockedPosition*)**

### Elements

**object**

Required. The **ToolBars** object.

**bstrName**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The name to be given to the new toolbar. The name
must be unique.

**vInitialDockedPosition**

***I/O***: Input ***R/O***: Optional ***DataType***: Long\
***Description***: A value indicating whether the new toolbar is to be
docked at the top, left, right, or bottom of the application window.
Select the **Constant** button for a list of constant values and names.
If omitted, the new toolbar will be floating.

[![](list.gif){border="0" width="12"
height="11"}](GM_untitled00000215.htm) Select to display values for this
argument.

### Return Value

***DataType:*** **ToolBar** object\
***Description:*** A **ToolBar** object representing the new toolbar.

### Remarks

New toolbars are not visible. To see the newly created toolbar, set the
**Visible** property to **True**.
