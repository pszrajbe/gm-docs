# AfterCustomRibbonSave Event

### Description

The **AfterCustomRibbonSave** event notifies listeners that a Custom
Ribbon has been saved.

### Syntax

object\_**AfterCustomRibbonSave(*strXMLConfigurationFile, cancel*)**

### Elements

**object**

Required. The **Application** object.

**strXMLConfigurationFile**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The full path and name of the XML configuration file
that is being saved as the Custom Ribbon.

**cancel**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not the save was canceled.

### Return Value

None

### Remarks

An **AfterCustomRibbonSave** event is called for each
**BeforeCustomRibbonSave** event.
