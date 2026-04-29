# Close Method

### Description

The **Close** method closes the workspace represented by the
**Document** object. Without arguments, this method does not save
changes made to the workspace since the last save operation.

For the **Document** obect, the **Close** method accepts two optional
arguments. The first argument directs the **Close** method to save
changes to the workspace before closing it. The other argument directs
the **Close** method to save the changes to another filename before
closing the workspace.

### Syntax

object.**Close(*bSaveChanges, fileName*)**

### Elements

**object**

Required. This method is applicable to multiple objects. Select the
**Applies To** button to display a list of applicable objects.

**bSaveChanges (Document** object only)

***I/O***: Input ***R/O:*** Optional ***DataType:*** Boolean\
***Description:*** If this argument is **True**, changes to the
workspace are saved before it is closed. If this argument is **False**,
the workspace is closed without changes.

**fileName (Document** object only)

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The filename to assign to the saved workspace.
Optionally, a path name may be specified.

### Remarks

If the workspace has never been saved (that is, a new workspace) and
*bSaveChanges* is **True**, then a filename must be supplied.
