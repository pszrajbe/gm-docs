# FilterButtonVisible Property

### Description

The **FilterButtonVisible** property controls the display of the
**Filter** button on the control's GUI. When set to True, the **Filter**
button is displayed on the control, allowing the user to specify an
attribute filter on the selected feature class or query using the
**Filter** dialog box. When set to False, the **Filter** button is not
displayed.

### Syntax

object.**FilterButtonVisible**

### Elements

**object**

Required. The **GMFeatureComboboxInput** object.

### DataType

Read-Write Boolean

### Remarks

The **FilterButtonVisible** and the **FilterStringTextBoxVisible**
properties are set at design time as they adjust the size of the control
(and its sub controls) on the GUI when they are set to True or False.

The default value is False. When set to False, it also forces the
**Filter String** textbox to be hidden. It will not modify the value of
the **FilterStringTextBoxVisible** setting.

When set to True, the GUI resizes accordingly.

See [Note on Refresh Behavior](CT_GMFeatureComboboxInput_Object.htm).
