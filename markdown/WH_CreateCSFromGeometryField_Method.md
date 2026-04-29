# CreateCSFromGeometryField Method

### Description

The **CreateCSFromGeometryField** method creates a **CoordSystem**
object from a geometry **GField** using it\'s "CoordSystem" extension.

### Syntax

object. **CreateCSFromGeometryField(*GeometryField, CoordSystem*)**

### Elements

**object**

Required. The **ServerTransService** object.

**GeometryField**

***I/O***: Input ***R/O:*** Required ***DataType:*** GField object\
***Description:*** The geometry field which implements the "CoordSystem"
extension.

**CoordSystem**

***I/O***: Output ***R/O:*** Required ***DataType:*** CoordSystem
object\
***Description:*** The returned **CoordSystem** object.

### Remarks

This method will create the **CoordSystem** object internally.
