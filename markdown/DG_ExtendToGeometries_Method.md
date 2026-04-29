# ExtendToGeometries Method

### Description

The **ExtendToGeometries** method's purpose is to extend a geometry to
another geometry. The *InputPoint* parameter defines which side of the
*InputGeometry* is to be extended. The *TargetGeometries* is a set of
candidate geometries to which to extend. The main purpose of this
function is to help the automation user fix undershoots so that clean
topology can be maintained.

### Syntax

ExtendToGeometries**(*InputGeometry, InputPoint, TargetGeometries,
NewGeometry, ExtendedGeometry, AppendSegment*)**

### Elements

**InputGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: IDispatch\
***Description***: The geometry to Extend. The types of geometries
allowed are polyline and composite polyline.

**InputPoint**

***I/O***: Input ***R/O:*** Required ***DataType***: Point\
***Description:*** Defines to which end the extension is to be added.

**TargetGeometries**

***I/O***: Input ***R/O:*** Required ***DataType***: IDispatch\
***Description:*** A geometry collection that contains a set of
candidate geometries to which to extend the *InputGeometry*.

**NewGeometry**

***I/O***: Output

*R/O:* Required ***DataType***: IDispatch\
***Description:*** A copy of the *InputGeometry* with an extra point
which defines the extension.

**ExtendedGeometry**

***I/O***: Output ***R/O:*** Required ***DataType***: IDispatch\
***Description:*** The extended portion only of the *NewGeometry* (not
the original geometry).

**AppendSegment**

***I/O***: Input ***R/O:***Optional ***DataType***: Variant\
***Description:*** An optional parameter whose default value is True. If
True, a new segment is added to the *InputGeometry* to form the extended
portion. If False, the end point of the *InputGeometry* is extended
collinearly to the end of the extended portion. Thus, the segment is
extended and no new segment is added.
