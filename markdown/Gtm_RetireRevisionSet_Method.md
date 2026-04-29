# RetireRevisionSet Method

### Description

The **RetireRevisionSet** method closes a revision, marks the specified
revision set as retired in the GDOSYS.LTT_REVISION_SETS table, and sets
the retire date. Any uncommitted features associated with the revision
set being retired are discarded.

### Syntax

object.**RetireRevisionSet(*RevisionSetName*)**

### Elements

**object**

Required. The **Transaction** object.

**RevisionSetName**

***I/O:*** Input ***R/O***: Required ***DataType***: String\
***Description:*** Name of revision set to retire.

### Remarks

**Note**: Only \"leaf\" revision sets can be deleted.
