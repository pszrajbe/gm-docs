# Zoom Method

### Description

The **Zoom** method increases or decreases the amount of detail shown in
the Map View window (objects resize to fit within the window). Through
this method, the zoom can be specified to zoom in (object display size
increases and a smaller area is shown) or zoom out (object display size
decreases and a larger area is shown).

Furthermore, the zoom can be specified to extend from the center of the
current Map View display or from a specified point. If the zoom is from
a selected point, the area of detail can be redrawn in two ways. The
first way is with the selected point in the center of the Map View. The
second way is with the selected point stationary within the Map View.

### Syntax

object.**Zoom(*bZoomOut, bZoomOnCntrPoint, zoomPointX, zoomPointY,
zoomPointZ, bMoveToCenter*)**

### Elements

**object**

Required. The **GMMapview** object.

**bZoomOut**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Specifies if zoom is in or out. If this argument is
**True**, the zoom is outward.

**bZoomOnCntrPoint**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Specifies if the zoom extends from the center of the
current Map View display or from a specified point. If this argument is
**True**, the zoom extends from the center point, and the *zoomPointX*,
*zoomPointY*, and *zoomPointZ* arguments are ignored. If this argument
is **False**, the zoom extends from the specified point on the current
Map View display.

**zoomPointX**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *X* coordinate of the point from which to extend
the zoom. This argument is only used if the *bZoomOnCntrPoint* argument
is **False**. If the *bZoomOnCntrPoint* argument is **True**, set the
*zoomPointX* argument to any valid Double value.

**zoomPointY**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Y* coordinate of the point from which to extend
the zoom. This argument is only used if the *bZoomOnCntrPoint* argument
is **False**. If the *bZoomOnCntrPoint* argument is **True**, set the
*zoomPointY* argument to any valid Double value.

**zoomPointZ**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Z* coordinate of the point from which to extend
the zoom. This argument is only used if the *bZoomOnCntrPoint* argument
is **False**. If the *bZoomOnCntrPoint* argument is **True**, set the
*zoomPointZ* argument to any valid Double value.

**bMoveToCenter**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Boolean\
***Description:*** Determines if the point from which to zoom is
centered in the Map view or remains in its current location. This
argument is only used if the *bZoomOnCntrPoint* argument is **False**.

### Remarks

The [**ZoomFactor**](MV_ZoomFactor_Property.htm) property of the
**GMMapview** object determines the extent of the zoom. Set the desired
zoom factor before calling the **Zoom** method.

The Map View has a display limit. If the **Zoom** method causes the Map
View to exceed this limit, an error occurs.

This method does not automatically repaint the Map View screen.
Therefore, use the **Refresh** method to redisplay the Map View.
