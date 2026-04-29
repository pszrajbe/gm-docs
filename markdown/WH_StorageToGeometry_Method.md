# StorageToGeometry Method

### Description

The **StorageToGeometry** method creates a geometry object from a GDO
geometry blob (a byte array).

### Syntax

object.**StorageToGeometry(*chunk, geometry*)**

### Elements

**object**

Required. The **GeometryStorageService** object.

**chunk**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** The storage blob containing the stored geometry.

**geometry**

***I/O***: Output ***R/O:*** Required ***DataType:*** Object\
***Description:*** The geometry object returned from the stored blob.
