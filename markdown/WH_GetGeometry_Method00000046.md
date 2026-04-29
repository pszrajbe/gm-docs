# GetGeometry Method

### Description

The **GetGeometry** method returns the geometry object contained in a
specified **GField** object of a recordset. The **GField**.**Type**
property must be *gdbSpatial*.

### Syntax

object.**GetGeometry(*field, geometry*)**

### Elements

**object**

Required. The **GeometryStorageService** object.

**field**

***I/O***: Input ***R/O:*** Required ***DataType:*** GField Object\
***Description:*** The **GField** object (of Type=*gdbSpatial*) of a
recordset containing the geometry.

**geometry**

***I/O***: Output ***R/O:*** Required ***DataType:*** Geometry Object\
***Description:*** The geometry object contained in the specified field.
