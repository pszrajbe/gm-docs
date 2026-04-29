# BeginProperties Event

### Description

The **BeginProperties** event is raised at the beginning of the
properties operation.

### Syntax

object\_**BeginProperties(*Cancel, makeReadOnly, showDialog*)**

### Elements

**object**

Required. The **CustomPropertiesAdvisor** object

**Cancel**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** This value is set to True by the event handler to
indicate to cancel the operation.

**makeReadOnly**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** This value is set to True by the event handler to
indicate that the properties cannot be edited.

**showDialog**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** This value is set to True by the event handler to
indicate that the Properties dialog is to be displayed.

### Return Type

Nothing

### Remarks

The default value of the *Cancel* argument is False, meaning that by
default the operation is performed. The default value of the
*makeReadOnly* argument is the same as the value of the advisor's
*ReadOnly* property. If the value is True, then by default no GField
objects can be edited. If the value is False, then by default any GField
objects with an Updatable property set to True can be edited.

The default value of the *showDialog* argument is derived from both the
advisor's *AlwaysShowDialog* property and the Display Properties dialog
for new features application option. If the value of the
*AlwaysShowDialog* property is True, the argument value is True, and, by
default, the Properties dialog is displayed. If the value of the
*AlwaysShowDialog* property is False, the default value of the
*showDialog* argument is derived from the Display Properties dialog for
new features application option. If the option is on, the argument value
is True, and, by default, the Properties dialog is displayed. If the
option is off, the argument value is False, and, by default, the
Properties dialog is not displayed.
