# SnapShot Method

### Description

The **SnapShot** method causes the contents of the specified View to be
copied to the clipboard as both a bitmap and/or an enhanced metafile.

### Syntax

object.**Snapshot(*View*)**

### Elements

**object**

Required. The **ClipboardService** object.

**View**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***:

### Remarks

This method works with a MapView and a DataView. If any other type of
argument is passed in, an exception will be thrown.
