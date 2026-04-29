# AddGeometryBlob Method

### Description

The **AddGeometryBlob** method converts a given GDO geometry blob to the
internal representation and appends it to the current feature and group.

### Syntax

object.**AddGeometryBlob(*blob*)**

### Elements

**object**

Required. The **TopoFactory** object.

**blob**

***I/O:*** Input ***R/O***: Required ***DataType***: VARIANT\
***Description***: Blob is a GDO geometry blob.

### Remarks

An exception is thrown if the format of the blob is invalid or if the
blob type is unsupported.
