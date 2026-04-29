# AfterOperation Event

### Description

The **AfterOperation** event is raised to indicate that the process that
deletes the features has ended.

### Syntax

object\_**AfterOperation(*Canceled*)**

### Elements

**object**

Required. The **CustomDeleteFeatureAdvisor** object.

**Canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not the delete processing was
canceled. The default value is False.
