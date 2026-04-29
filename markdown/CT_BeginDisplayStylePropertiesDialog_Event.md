# BeginDisplayStylePropertiesDialog Event

### Description

The **BeginDisplayStylePropertiesDialog** event is raised before the
**Style Properties** dialog box is displayed. Generally, the dialog is
invoked by the user\'s selecting the right-click menu.

### Syntax

object\_**BeginDisplayStylePropertiesDialog(*Cancel, LegendEntry,
StyleFolder, vPreferenceSet*)**

### Elements

**object**

Required. The **GMLegendView** control.

**Cancel**

***I/O***: Input/Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Whether or not to cancel the standard operation. If
True, the standard **Style Properties** dialog box does not display. If
there are multiple event handlers and one of them specifies True for
this parameter, all subsequent event handlers are not executed.

**LegendEntry**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The legend entry to edit.

**StyleFolder**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The style folder used internally by the event
handler.

**vPreferenceSet**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: The preference set used internally by the event
handler.

### Remarks
