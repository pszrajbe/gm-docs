# AfterOperation Event

### Description

The **AfterOperation** event is raised to indicate that the process of
changing the underlying store of a feature has ended.

### Syntax

object\_**AfterOperation(*Canceled*)**

### Elements

**object**

Required. The **CustomChangeFeatureClassAdvisor** object.

**Canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not the change feature class
processing was canceled. The default value is False.

### Remarks
