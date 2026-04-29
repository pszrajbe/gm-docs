# GetTransFromCSMtoServer Method

### Description

The **GetTransFromCSMtoServer** method returns the cached transformation
between the **CoordSystemsMgr**\'s **CoordSystem** and the coordinate
system in a server designated by it's globally unique coordinate system
identifier. This transformation is cached in the
**CoordSystemsMgr.AltCoordSystemPaths** collection, and is indexed by
the globally unique identifier.

### Syntax

object.**GetTransFromCSMtoServer(*CoordSystemsMgr, CSGuid,
CSMtoServerTransformation*)**

### Elements

**object**

Required. The **ServerTransService** object.

**CoordSystemsMgr**

***I/O***: Input ***R/O:*** Required ***DataType:*** CoordSystemsMgr
object\
***Description:*** The **CoordSystemsMgr** object which defines a single
coordinate system and contains cached transformations between this
coordinate system and other coordinate systems. Within GeoMedia, this is
the **CoordSystemsMgr** object owned by the **Document** object or the
**GMMapview** object.

**CSGuid**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** The identifier for the coordinate system.

**CSMtoServerTransformation**

***I/O***: Output ***R/O:*** Required ***DataType:*** AltCoordSystemPath
object\
***Description:*** The **AltCoordSystemPath** object that exposes the
transformation between the **CoordSystemsMgr**'s **CoordSystem** object
and the server's coordinate system.

### Remarks
