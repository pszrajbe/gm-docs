# UpdateSnappedFeatureOptions Object

### Description

**Note:** This object is used only with Advanced Feature Model (AFM)
add-on applications.

This object is populated by an operation of type UpdateSnappedFeature
with the processing options that determine its behavior. The object is
then passed to the operation\'s controlling object through the
**OverrideOptions** event on the **CustomUpdateSnappedFeatureAdvsr**
object. The controlling object can then change the processing options on
this object in order to alter the operation\'s behavior. Currently, the
options specified by this object are as follows:

- **Break** - Indicates whether or not to break a linear feature into
  two new features at the snap point.
- **AddCoincidentVertex** - If the **Break** option is off, if the break
  behavior fails, or if the snapped feature is an area feature, this
  option indicates whether or not to maintain coincidence between the
  snapping and snapped features by adding a coincident vertex to the
  snapped feature at the snap point.
- **SegmentArcWhenInsertingVertex** - When the **AddCoincidentVertex**
  option is on, and the snapped feature is an arc, this option indicates
  whether or not to convert the arc into a composite polyline of two
  arcs with a common endpoint at the snap point. If this option is off
  in this case, a coincident vertex is not added.

An example of how this object is used: When the UpdateSnappedFeature
Operation populates it with the GeoMedia Professional *break* and
*maintain coincidence* preference settings, when it passes the object to
the controlling **UpdateConnectedLineOperation** object through the
**OverrideOptions** event, and when the **UpdateConnectedLineOperation**
object changes the options with the **ConnectedFeatureRule** object\'s
*break* and *maintain coincidence* property values.

### Remarks
