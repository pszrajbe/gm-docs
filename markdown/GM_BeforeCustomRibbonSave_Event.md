# BeforeCustomRibbonSave Event

### Description

The **BeforeCustomRibbonSave** event notifies listeners that a Custom
Ribbon is being saved, and provides the opportunity to cancel the save.

### Syntax

object\_**BeforeCustomRibbonSave(*strXMLConfigurationFile, cancel*)**

### Elements

**object**

Required. The **Application** object.

**strXMLConfigurationFile**

***I/O***: Input/Output ***R/O***: Required ***DataType***: String\
***Description***: The full path and name of the XML configuration file
that is being saved as the Custom Ribbon.

**cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not this operation should be
canceled. A value of True indicates that the event handler wants to stop
this operation. A value of False indicates that the event handler wants
to continue this operation. The default value is False.

### Return Value

None

### Remarks

If there are multiple event handlers and one of them sends back a value
of True for the *cancel* parameter, all subsequent event handlers are
not executed.
