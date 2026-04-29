# NewMapWindow Method

### Description

The **NewMapWindow** method creates a new **MapWindow** object and opens
a new Map View window for the workspace. The new window is added to the
**Windows** collection.

Optionally, the new Map View window can be opened with a specified
**Legend** object set. If opening a new Map View window with this
option, the **Legend** object must exist before creating the Map View
window. If the option is not used, an empty **Legend** object is created
for the new Map View window.

### Syntax

object.**NewMapWindow(*pLegend*)**

### Elements

**object**

Required. The **Document** object.

**pLegend**

***I/O***: Input ***R/O:*** Optional ***DataType:*** **Legend** object\
***Description:*** The **Legend** object to assign to the new Map View
window.

### Remarks

If a document file is currently open, close it before calling the
**Open** method.
