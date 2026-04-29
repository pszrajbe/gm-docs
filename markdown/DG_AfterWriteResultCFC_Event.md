# AfterWriteResult Event

### Description

The **AfterWriteResult** event is raised to indicate that the result of
changing the underlying store of the feature has been written to the
warehouse.

### Syntax

object\_**AfterWriteResult(*Canceled, FeatureClassChanged*)**

### Elements

**object**

Required. The **CustomChangeFeatureClassAdvisor** object.

**Canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not the change feature class
processing was canceled.

**FeatureClassChanged**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not the change feature class
processing actually succeeded.

### Remarks
