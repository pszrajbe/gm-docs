# SetGeometry Method

### Description

The **SetGeometry** method places a specified geometry object (such as a
**PolyLine** object) into a recordset field. The **GField**.**Type**
property for the recordset field must be set to *gdbSpatial.*

### Syntax

object.**SetGeometry(*field, geometry*)**

### Elements

**object**

Required. The **GeometryStorageService** object.

**field**

***I/O***: Input ***R/O:*** Required ***DataType:*** GField Object\
***Description:*** The **GField** object (of type = *gdbSpatial*)
receiving the geometry.

**geometry**

***I/O***: Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** The geometry blob to store in the specified record
set field.

### Remarks

The **GRecordSet**.**Edit** or the **GeRecordset**.**AddNew** method
must be called before the **SetGeometry** method. Otherwise an error
results. The **GRecordset**.**Update** method must be called after using
the **SetGeometry** method to save the new geometric data.
