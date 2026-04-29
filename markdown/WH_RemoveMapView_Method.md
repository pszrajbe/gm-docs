# RemoveMapView Method

### Description

The **RemoveMapView** method removes a **MapView** object from the
**GeometryDigitizeService** or **GeometryEditService** which was
previously added using **AddMapView**. The service will then no longer
display its geometry in that Map View.

### Syntax

object.**RemoveMapView(*MapView*)**

### Elements

**object**

Required. The **GeometryDigitizeService** or **GeometryEditService**
object.

**MapView**

***I/O***: Input ***R/O:*** Required ***DataType:*** Object\
***Description***: A **MapView** object which has previously been added
using **AddMapView**.

### Remarks

The primary map view is set through the **MapView** property. The
**MapView** object assigned to the **MapView** Property should not be
removed using **RemoveMapView**.
