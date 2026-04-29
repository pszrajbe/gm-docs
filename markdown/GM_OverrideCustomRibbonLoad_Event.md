# OverrideCustomRibbonLoad Event

### Description

The **OverrideCustomRibbonLoad** event notifies listeners that a Custom
Ribbon is being loaded, and provides the opportunity to override the
load.

### Syntax

object\_**OverrideCustomRibbonLoad(*strXMLConfigurationFile, cancel*)**

### Elements

**object**

Required. The **Application** object.

**strXMLConfigurationFile**

***I/O***: Input/Output ***R/O***: Required ***DataType***: String\
***Description***: The full path and name of the XML configuration file
that is being loaded as the Custom Ribbon.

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
