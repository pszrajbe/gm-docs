# FieldChanged Event

### Description

The **FieldChanged** event is fired when a value is changed in the
control. The container (such as the host form) is responsible for
handling the event.

### Syntax

object.**FieldChanged(*Field, Value*)**

### Elements

**object**

Required. The **GMProperties** object.

**Field**

***I/O***: Input ***R/O***: Required ***DataType***: **Gfield** object\
***Description***: **Gfield** object in the input record, of which the
value changed

**Value**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The new value of the GField.

### Remarks
