# CreateSimpleTransFromCSMtoCSF Method

### Description

The **CreateSimpleTransFromCSMtoCSF** method creates a transformation
between the **CoordSystemsMgr**\'s **CoordSystem** and the coordinate
system defined in the given coordinate system file (.csf). This
transformation is cached in the **CoordSystemsMgr.AltCoordSystemPaths**
collection, and is indexed by the **CoordSystem**'s globally unique
identifier (its **GUID**) property.

### Syntax

object.**CreateSimpleTransFromCSMtoCSF(*CoordSystemsMgr,
CoordSystemFile, CSMtoCSFTransformation*)**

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

**CoordSystemFile**

***I/O***: Input ***R/O:*** Required ***DataType:*** String\
***Description:*** File name of the coordinate system file.

**CSMtoCSFTransformation**

***I/O***: Output ***R/O:*** Required ***DataType:*** AltCoordSystemPath
object\
***Description:*** The **AltCoordSystemPath** object that exposes the
transformation between the **CoordSystemsMgr**'s **CoordSystem** object
and the coordinate system defined in the passed in coordinate system
file.

### Remarks
