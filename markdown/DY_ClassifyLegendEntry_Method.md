# ClassifyLegendEntry Method

### Description

The **ClassifyLegendEntry** method edits the legend entry object with
sub legend entries created for each of the items in the **GMCollection**
object.

### Syntax

object.**ClassifyLegendEntry(*\*pColl*)**

### Elements

**object**

Required. The **ThematicClassificationService** object.

**\*pColl**

***I/O***: Input ***R/O***: Required ***DataType***: **GMCollection**\
***Description***: See Remarks.

### Remarks

The **LegendEntry** property must be set before calling this method.
This method destroys the original contents of the legend entry,
including subordinate legend entries.

Sub legend entries are created, one for each **ThematicClass** item in
the **GMCollection** object. The style of the **ThematicClass** object
is associated with the corresponding sub legend entry created. If there
is no **Style** object associated with the **ThematicClass** object, the
style of the **LegendEntry** object is used to generate the **Style**
objects for the sub legend entries.

The sub legend entries are created in the input order of the
**ThematicClass** collection.
