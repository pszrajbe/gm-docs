# AfterAddGeometry Event

### Description

The **AfterAddGeometry** event is raised to to indicate whether or not
the process of adding geometry to the feature being digitized was
performed. If the process was performed, it does not necessarily mean
that geometry was added.

### Syntax

object\_**AfterAddGeometry(*Canceled, GeometryAdded, AddedGeometry,
CurrentGeometry, SnapResults, EndFeature*)**

### Elements

**object**

Required. The **CustomInsertFeatureAdvisor** object

**Canceled**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Indicates whether or not geometry was added to the
feature being digitized.

**GeometryAdded**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** If the *Canceled* argument is false, this argument
indicates whether or not geometry was added to the feature being
digitized. If the *Canceled* argument is True, this argument is False.

**AddedGeometry**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** If the *Canceled* argument is False, and the
*GeometryAdded* argument is True, this argument is the new geometry that
was added. If the *Canceled* argument is True, or the *GeometryAdded*
argument is False, this argument is null.

**CurrentGeometry**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** If the *Canceled* argument is False, and the
*GeometryAdded* argument is True, this argument is the geometry
currently being digitized after new geometry was added. If the
*Canceled* argument is True, or the *GeometryAdded* argument is False,
this argument is null.

**SnapResults**

***I/O:*** Input ***R/O:*** Required ***DataType:*** **GMCollection**\
***Description:*** If the *Canceled* argument is False, and the
*GeometryAdded* argument is True, this argument is the collection of
**SnapResult** objects snapped to exactly by the last vertex of the
added geometry. If the *Canceled* argument is True, or the
*GeometryAdded* argument is False, this argument is null.

**EndFeature**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** If the *Canceled* argument is False, this argument is
set by the event handler to indicate whether or not to end digitizing
and insert the feature at this point. If the *Canceled* argument is
True, this argument is ignored by the operation.

### Remarks
