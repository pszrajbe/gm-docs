# AddMapView Method

### Description

The **AddMapView** method allows the geometry objects appended to the
**GeometryDigitizeService** and the **GeometryEditService** to be viewed
in additional **MapView** objects.

### Syntax

object.**AddMapView(*MapView*)**

### Elements

**object**

Required. The **GeometryDigitizeService** or **GeometryEditService**
object.

**MapView**

***I/O***: Input ***R/O:*** Required ***DataType:*** GMMapview Object\
***Description***: A **MapView** object to additionally display geometry
in.

### Remarks

The primary map view is set through the **MapView** Property. The
**MapView** object assigned to the **MapView** Property should not be
added using **AddMapView**.
