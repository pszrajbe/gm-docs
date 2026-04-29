# TrimToGeometries Method

### Description

The **TrimToGeometries** method's purpose is to trim a geometry to
another geometry which crosses it. The InputPoint defines which side of
the InputGeometry is to be trimmed. The CrossingGeometries parameter is
a set of candidate geometries to which to trim. The main purpose of this
function is to help the automation user fix overshoots so that clean
topology can be maintained.

### Syntax

TrimToGeometries**(*InputGeometry, InputPoint, CrossingGeometries,
NewGeometry, TrimmedGeometry*)**

### Elements

**InputGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: IDispatch\
***Description***: InputGeometry is the geometry to trimmed. The types
of geometries allowed are line, polyline, and arc.

**InputPoint**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description:*** InputPoint defines on which end the trimming is to be
performed.

**CrossingGeometries**

***I/O***: Input ***R/O***: Required ***DataType***: IDispatch\
***Description:*** CrossingGeometries is a geometry collection
containing a set of candidate geometries to which to trim the
InputGeometry.

**NewGeometry**

***I/O***: Output ***R/O***: Required ***DataType***: IDispatch\
***Description:*** NewGeometry is a copy of the InputGeometry minus the
portion that was trimmed.

**TrimmedGeometry**

***I/O***: Output ***R/O***: Required ***DataType***: IDispatch\
***Description:*** TrimmedGeometry is the geometry portion of the
InputGeometry that was trimmed.

### Remarks
