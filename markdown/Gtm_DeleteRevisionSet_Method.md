# DeleteRevisionSet Method

### Description

The **DeleteRevisionSet** method deletes a revision set from the
GDOSYS.LTT_REVISION_SETS table. Only revision sets that have not been
used to commit edits to the database can be deleted.

### Syntax

object.**DeleteRevisionSet(*RevisionSetName*)**

### Elements

**object**

Required. The **Transaction** object.

**RevisionSetName**

***I/O:*** Input ***R/O:*** Required ***DataType***: String\
***Description:*** Name of the revision set to delete.

### Remarks

**Note**: Only \"leaf\" revision sets can be deleted.
