# ErrorOccurred Event

### Description

The **ErrorOccurred** event is fired by the geocoding directory service
when it encounters an invalid dataset while loading a geocoding
directory.

### Syntax

object\_**ErrorOccurred(*ErrNo, ErrSrc, ErrDesc, bContinue*)**

### Elements

**object**

Required. The **GeocodingDirectoryService** object.

**ErrNo**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: The error number.

**ErrSrc**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The text string of the error.

**ErrDesc**

***I/O***: Input ***R/O***: Required ***DataType***: ErrDesc\
***Description***: A description of the error.

**bContinue**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Whether or not to continue See the **Remarks**.

### Remarks

This event is fired when the schema is correct, and only the values are
invalid. If the schema is incorrect, this event is not fired; instead,
an exception is raised.

The caller of the **LoadDirectory** method may handle this event and set
the *bContinue* argument to specify whether to continue loading with the
next dataset in the geocoding directory or to abort. The *ErrNo*,
*ErrSrc*, and *ErrDesc* information can be used to take a specific
action for a particular type of error. If the event is not handled by
the caller, the default value of *bContinue* is False; that is, the
service raises the error message and aborts.

For example, the **FindAddress** control uses this event to let you
specify whether or not to continue loading the next dataset in the
geocoding directory. The control displays a confirmation dialog and,
depending on your input, sets the *bContinue* argument.
