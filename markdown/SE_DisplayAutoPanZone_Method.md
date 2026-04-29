# DisplayAutoPanZone Method

### Description

The **DisplayAutoPanZone** method displays or hides an outline of the
auto pan zone boundary. The auto pan boundary is a rectangle that
depicts the extents of the auto pan zone. The auto pan zone is the
region between the boundary and the window edges.

The boundary is displayed according to the **LinearStyle** object
assigned to the **AutoPanZoneDisplayStyle** property.

### Syntax

object.**DisplayAutoPanZone(*DisplayToggle*)**

### Elements

**object**

Required. The **AutoPanService** object.

**DisplayToggle**

***I/O***: Input ***R/O:*** Required ***DataType:*** Boolean\
***Description***: Controls the display of the auto zone border. If this
value is **True**, the auto zone border is displayed.

### Remarks
