# GeometryToStorage Method

### Description

The **GeometryToStorage** method creates a GDO geometry blob (a byte
array) from a geometry object. The purpose of creating the blob is to
store the geometric information in a GDO **GField** designated for
geometry. This **GField** is of type *gdbSpatial*.

### Syntax

object.**GeometryToStorage(*geometry, chunk*)**

### Elements

**object**

Required. The **GeometryStorageService** object.

**geometry**

***I/O***: Input ***R/O:*** Required ***DataType:*** Geometry Object\
***Description:*** The geometry object to be stored in the database.

**chunk**

***I/O***: Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** The storage blob containing the stored geometry.
