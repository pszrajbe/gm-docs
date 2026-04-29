# AutoPanZoneDisplayStyle Property

### Description

The **AutoPanZoneDisplayStyle** property controls the display
characteristics of the line showing the auto pan zone. This property
points to a **LinearStyle** object. This object is created by default
with the **AutoPanService** object. The property can also be set to a
custom-defined **LinearStyle** object.

### Syntax

object.**AutoPanZoneDisplayStyle**

### Elements

**object**

Required. The **AutoPanService** object.

### DataType

Read-write **LinearStyle** object

### Remarks

The **DisplayAutoPanZone** method must be used to display the auto pan
zone.
