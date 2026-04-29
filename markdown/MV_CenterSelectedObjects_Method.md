# CenterSelectedObjects Method

### Description

The **CenterSelectedObjects** method finds the center point of the
**MapSelectedObjects**, and then moves this center point to the center
of the Map Window. The center point of the **MapSelectedObjects** is
determined using the center of the MBR of all selected geometries. If
there is no object in **MapviewSelectedObjects**, this method returns
without error.

### Syntax

object.**CenterSelectedObjects**

### Elements

**object**

Required. The **GMMapView** object.

### Remarks

This method does not automatically repaint the Map View screen.
Therefore, use the **Refresh** method to display the centered Map View.
