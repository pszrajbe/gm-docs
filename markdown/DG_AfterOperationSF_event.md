# AfterOperation Event

### Description

The **AfterOperation** event is raised to indicate that the process that
splits the features has ended.

### Syntax

object\_**AfterOperation(*Canceled*)**

### Elements

**object**

Required. The **CustomSplitFeatureAdvisor** object.

**Canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not the split processing was
canceled. The default value is False.

### Remarks
