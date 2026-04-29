# FilterStringTextBoxVisible Property

### Description

The **FilterStringTextBoxVisible** property controls the display of the
**Filter String** textbox on the control's GUI. When set to True, the
**Filter string** textbox is displayed on the control, allowing the user
to manually create or modify an attribute filter on the selected feature
class or query. When set to False, the **Filter string** textbox is not
displayed.

### Syntax

object.**FilterStringTextBoxVisible**

### Elements

**object**

Required. The **GMFeatureComboboxInput** object.

### DataType

Read-Write Boolean

### Remarks

The **FilterButtonVisible** and the **FilterStringTextBoxVisible**
properties are set at design time as they adjust the size of the control
(and its sub controls) on the GUI when they are set to True or False.

The default value is False. When set to True, the GUI resizes
accordingly.

See [Note on Refresh Behavior](CT_GMFeatureComboboxInput_Object.htm).
