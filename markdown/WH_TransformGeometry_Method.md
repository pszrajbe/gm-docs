# TransformGeometry Method

### Description

The **TransformGeometry** method transforms a geometry object using an
**AltCoordSystemPath** object. This **AltCoordSystemPath** object is a
transformation between a **CoordSystemsMgr**'s **CoordSystem** and some
other coordinate system. Within GeoMedia, this is usually a
transformation to a server's coordinate system designated by that
coordinate system's globally unique identifier.

### Syntax

object.**TransformGeometry(*Geometry, Transformation, Direction*)**

### Elements

**object**

Required. The **ServerTransService** object.

**Geometry**

***I/O***: Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** The geometry object to transform.

**Transformation**

***I/O***: Input ***R/O:*** Required ***DataType:*** AltCoordSystemPath
object\
***Description:*** The **AltCoordSystemPath** object that exposes the
transformation between the **CoordSystemsMgr**'s **CoordSystem** object
and the server's coordinate system.

**Direction**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The direction of transformation.

[![](list.gif){border="0" width="12"
height="11"}](WH_untitled00000156.htm) Select to display values for this
argument.

### Remarks
