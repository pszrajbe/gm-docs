# BeforeAddGeometry Event

### Description

The **BeforeAddGeometry** event is raised to indicate that geometry is
about to be added to the feature being digitized.

### Syntax

object\_**BeforeAddGeometry(*InputObject, CurrentGeometry, SnapResults,
Cancel*)**

### Elements

**object**

Required. The **CustomInsertFeatureAdvisor** object

**InputObject**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** Either the **Point** or geometry object being added.
If it is a point, it could represent the origin of a point feature, the
end of a new segment of a linear or area feature, a part of the
definition of an arc, or the end of a section of the geometry being
copied from another feature, depending on the operation state.

**CurrentGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description:*** The geometry currently being digitized, before the
*InputObject* geometry is added.

**SnapResults**

***I/O***: Input ***R/O***: Required ***DataType***: **GMCollection**\
***Description:*** The **SnapResult** objects being snapped to by the
geometry being added.

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** This argument is set by the event handler to indicate
whether or not to cancel the operation\'s adding of the geometry.

### Remarks
