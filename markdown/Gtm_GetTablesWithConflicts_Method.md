# GetTablesWithConflicts Method

### Description

The **GetTablesWithConflicts** method returns the names of the tables
that contain features that have conflicts based on the given revision
set.

### Syntax

object.**GetTablesWithConflicts(*RevisionSetName*)**

### Elements

**object**

Required. The **Transaction** object.

**RevisionSetName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** Name of the revision set that contains tables with
conflicts.

### Return Value

***DataType***: Variant\
***Description:*** An array of strings that contain the fully qualified
(owner.tablename) names of the tables that have conflicts.

### Remarks
