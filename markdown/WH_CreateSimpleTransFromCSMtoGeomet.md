# CreateSimpleTransFromCSMtoGeometryField Method

### Description

The **CreateSimpleTransFromCSMtoGeometryField** method creates a
transformation between the **CoordSystemsMgr**\'s **CoordSystem** and
the coordinate system of the given geometry field. This transformation
is cached in the **CoordSystemsMgr.AltCoordSystemPaths** collection, and
is indexed by the **GField. CoordSystemGUID** globally unique coordinate
system identifier property.

### Syntax

object.**CreateSimpleTransFromCSMtoGeometryField(*CoordSystemsMgr,
GeometryField, CSMtoGeometryFieldTransformation*)**

### Elements

**object**

Required. The **ServerTransService** object.

**CoordSystemsMgr**

***I/O***: Input ***R/O:*** Required ***DataType:*** CoordSystemsMgr
object\
***Description:*** The **CoordSystemsMgr** object which defines a single
coordinate system and contains cached transformations between this
coordinate system and other coordinate systems. Within GeoMedia, this is
the **CoordSystemsMgr** object owned by the **Document** object (in the
context of the GeoMedia application framework) or the **GMMapview**
object.

**GeometryField**

***I/O***: Input ***R/O:*** Required ***DataType:*** GField Object\
***Description:*** The geometry field which implements the "CoordSystem"
extension.

**CSMtoGeometryFieldTransformation**

***I/O***: Output ***R/O:*** Required ***DataType:*** AltCoordSystemPath
object\
***Description:*** The **AltCoordSystemPath** object that exposes the
transformation from the **CoordSystem** object (owned by
**CoordSystemsMgr** specified in by the *CoordSystemsMgr* argument) to
the coordinate system of the geometry field.

### Remarks
