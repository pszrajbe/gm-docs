# MaxFeatures Property

### Description

The **MaxFeatures** property specifies the upper limit on the number of
features that can be exported.

### Syntax

**object.MaxFeatures** = 100

### Elements

**object**

Required. The **ExportToGeoRSSService** object.

### DataType

Read-Write Long

### Remarks

Optional. The default value is 0. This optional property places an upper
limit on the number of features that can be exported in a given
invocation of the **Execute** method. If this property is not set or is
set to \<= 0, an unlimited number of features can be exported.
