# OptionsButtonVisible Property

### Description

The **OptionsButtonVisible** property indicates whether or not to
display the **Options** button on the Queued Edit control.

### Syntax

object.**OptionsButtonVisible**

### Elements

**object**

Required. The **GMQueuedEditControl** object.

### DataType

Read-Write Boolean

### Remarks

This property is required. The default value is True.

If the **OptionsLocatorTabVisible**, **OptionsViewTabVisible**, and
**OptionsGeneralTabVisible** are set to False, the **OptionsVisible**
property is set to False. This value cannot be changed back to True
until one of the Tab properties are set to True.
