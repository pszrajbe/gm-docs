# BeginDisplayPropertiesDialog Event

### Description

The **BeginDisplayPropertiesDialog** event is raised before the
Properties dialog box is displayed.

### Syntax

object\_**BeginDisplayPropertiesDialog(*Cancel, DialogCancelled*)**

### Elements

**object**

Required. The **CustomPropertiesAdvisor** object

**Cancel**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Indicates whether or not to display the Properties
dialog box.

**DialogCancelled**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** Indicates whether or not the user cancelled the
Properties dialog box.

### Remarks

If the *Cancel* parameter is set to True, the command skips its display
of the Properties dialog box. If *Cancel* is set to True, the
*DialogCancelled* parameter value is used to set the **DialogCancelled**
property on the advisor.
