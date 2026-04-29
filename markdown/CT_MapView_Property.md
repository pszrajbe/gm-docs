# MapView Property

### Description

The **MapView** property references the MapView that is considered as
the active MapView by the Precision Coordinate Control. The active
MapView is set either explicitly using this property or implicitly
whenever the Precision Coordinate Control\'s embedded **EventControl**
raises a **GainedFocus** event regarding one of its MapViews (the
Precision Coordinate Control\'s reaction to the event is to set the
MapView which has gained focus as its active MapView). The active
MapView is used to update the contents of the Current Coordinate Format
combo box (referencing default units and formatting information from the
**UnitAndFormatSpec** object contained within the
**MapView.CoordSystemsMgr.CoordSystem**). It is also used as the MapView
for generation of the **MouseDown** event produced by a precision keyin
and as the MapView referenced by the **DisplayWorldPoint** method. Some
applications require an ordered shutdown. This property gives such
applications the ability to manually remove this reference.

### Syntax

object.**MapView**

### Elements

**object**

Required. The **GMPrecisionCoordinate** object.

### DataType

Read-write Object

### Remarks

Typically, a **MapView** reference is given to a
**GMPrecisionCoordinate** control by using the control's embedded
**EventControl** (adding the MapView to the EventControl). This property
is most useful for forcing the **GMPrecisionCoordinate** control to
release its reference. When explicitly setting this property to a
particular MapView, the MapView must have been added to the Precision
Coordinate Control\'s embedded **EventControl** via that Event
Control\'s **AddMapView** method.
