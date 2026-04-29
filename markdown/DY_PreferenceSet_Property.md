# PreferenceSet Property

### Description

The **PreferenceSet** property is the container for the dialog box\'s
preference settings.

### Syntax

Set Object.**PreferenceSet** = objPS\
Set objPS = Object.**PreferenceSet**

### Elements

**object**

Required. The **StylePropertiesDialog** object.

### DataType

Read-write **PreferenceSet**

### Remarks

Setting this property before calling the **Show** method is optional. If
**PreferenceSet** is not provided, the dialog box is displayed with
default settings, and new settings are not preserved for the dialog box
sessions that follow.
