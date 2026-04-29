# BeforeClearObjects Event

### Description

The **BeforeClearObjects** event notifies listeners that the
**Document.SelectedObjects** collection will be cleared.

### Syntax

object\_**BeforeClearObjects(*pvbCancel*)**

### Elements

**object**

Required. The **DocSelectedObjects** object.

**pvbCancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: A return flag that indicates whether the operation
should be canceled.
