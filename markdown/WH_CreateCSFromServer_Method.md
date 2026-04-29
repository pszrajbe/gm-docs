# CreateCSFromServer Method

### Description

The **CreateCSFromServer** method creates a **CoordSystem** object from
a row in the server's Coordinate System table identified by it\'s
globally unique coordinate system identifier.

### Syntax

object.**CreateCSFromServer(*CSGuid, Database, CoordSystem*)**

### Elements

**object**

Required. The **ServerTransService** object.

**CSGuid**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** The identifier for the coordinate system.

**Database**

***I/O***: Input ***R/O:*** Required ***DataType:*** GDatabase object\
***Description:*** The database containing the coordinate system table
for the coordinate system.

**CoordSystem**

***I/O***: Output ***R/O:*** Required ***DataType:*** CoordSystem
object\
***Description:*** The returned **CoordSystem** object.

### Remarks
