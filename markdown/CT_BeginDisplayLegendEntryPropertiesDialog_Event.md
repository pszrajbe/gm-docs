# BeginDisplayLegendEntryPropertiesDialog Event

### Description

The **BeginDisplayLegendEntryPropertiesDialog** event is raised before
the **Legend Entry Properties** dialog box is displayed. Generally, the
dialog box is invoked by the user\'s displaying the right-click menu or
double clicking on the key of the legend entry.

### Syntax

object\_**BeginDisplayLegendEntryPropertiesDialog(*Cancel, LegendEntry,
ColorSchemes, StyleFolder, vPreferenceSet*)**

### Elements

**object**

Required. The **GMLegendView** control.

**Cancel**

***I/O***: Input/Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Whether or not to cancel the standard operation. If
True, the standard Legend Entry Properties dialog box does not display.
If there are multiple event handlers and one of them specifies True for
this parameter, all subsequent event handlers are not executed.

**LegendEntry**

***I/O***: Input/Output ***R/O***: Required ***DataType***: Object\
***Description***: The legend entry to edit.

**ColorSchemes**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The color schemes used internally by the event
handler.

**StyleFolder**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The style folder used internally by the event
handler.

**vPreferenceSet**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: The preference set used internally by the event
handler.

### Remarks
