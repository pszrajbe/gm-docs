# CreateSimpleTransFromServertoServer Method

### Description

The **CreateSimpleTransFromServertoServer** method creates
transformations between the **CoordSystemsMgr**\'s **CoordSystem** and
the coordinate system in two servers designated by their globally unique
coordinate system identifiers. This transformations are cached in the
**CoordSystemsMgr.AltCoordSystemPaths** collection, and is indexed by
their globally unique identifiers.

### Syntax

object.**CreateSimpleTransFromServertoServer(*CoordSystemsMgr,
FirstCSGuid, FirstDatabase, SecondCSGuid, SecondDatabase*)**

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

**FirstCSGuid**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** The identifier for the first coordinate system.

**FirstDatabase**

***I/O***: Input ***R/O:*** Required ***DataType:*** GDatabase object\
***Description:*** The database containing the coordinate system table
for the first coordinate system.

**SecondCSGuid**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** The identifier for the second coordinate system.

**SecondDatabase**

***I/O***: Input ***R/O:*** Required ***DataType:*** GDatabase object\
***Description:*** The database containing the coordinate system table
for the second coordinate system.

### Remarks
