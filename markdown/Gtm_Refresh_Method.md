# Refresh Method

### Description

The **Refresh** method refreshes an optimistic revision set that is not
automatically refreshed. The method applies any non-conflicting changes
in its parent revision set that have been committed by other revision
sets since this revision set was created or refreshed.

### Syntax

object.**Refresh(*RevisionSetName, TableName*)**

### Elements

**object**

Required. The **Transaction** object.

**RevisionSetName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** Name of the revision set that contains the features
to refresh.

**TableName**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Optional string that contains the table name to
refresh.

### Remarks

This method updates the base versions of the features that are
refreshed. The new base versions will be the parent revision set
versions of the features that were brought into the revision set.
