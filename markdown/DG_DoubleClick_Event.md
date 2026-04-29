# DoubleClick Event

### Description

The **DoubleClick** event is sent to the **GMDigitizingTabletInterface**
object's container when a Wintab event is received by the control from
the digitizing tablet, which is the equivalent of a **DoubleClick**
event in the **Windows** model.

### Syntax

object.**DoubleClick(*Button, LogBtn, Key, X, Y, Z*)**

### Elements

**object**

Required. The **GMDigitizingTabletInterface** object.

**Button**

***I/O***: Output ***R/O:*** Required ***DataType:*** Long\
***Description***: If the cursor button has been mapped to the left,
right, or middle mouse button, this argument uses standard VB codes
(*vbLeftButton*=1, *vbRightButton=2,* or *vbMiddleButton*=4); otherwise
it is zero.

**LogBtn**

***I/O***: Output ***R/O:*** Required ***DataType:*** Long\
***Description***: If a cursor button was pressed, this argument
contains the logical button number of the button (in range (0-15). If no
button was pressed, the value is -1.

**Key**

***I/O***: Output ***R/O:*** Required ***DataType:*** Long\
***Description***: This argument can have any logical combination of the
standard VB metakey or "shift key" codes (*vbShiftMask*=1,
*vbCtrlMask*=2, *vbAltMask*= 4), or it is zero if no metakey was
indicated.

**X**

***I/O***: Output ***R/O:*** Required ***DataType:*** Double\
***Description***: X-coordinate after least squares transformation.
After digitizer registration this argument is usually in world
coordinates; before registration or if no **LeastSquares** object is
supplied, it is in native digitizer coordinates.

**Y**

***I/O***: Output ***R/O:*** Required ***DataType:*** Double\
***Description***: Y-coordinate after least squares transformation.
After digitizer registration this argument is usually in world
coordinates; before registration or if no **LeastSquares** object is
supplied, it is in native digitizer coordinates.

**Z**

***I/O***: Output ***R/O:*** Required ***DataType:*** Double\
***Description***: Z-coordinate after least squares transformation.
After digitizer registration this argument is usually the Map View's
active Z; before registration or if no **GMMapView** object is supplied,
it is zero.

### Remarks

The events sent by the **GMDigitizingTabletInterface** object do not
necessarily correspond one-to-one with digitizing tablet cursor state
changes.
