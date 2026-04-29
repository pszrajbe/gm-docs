# GetLegendEntryClasses Method

### Description

The **GetLegendEntryClasses** method returns the current set of legend
entry values for the input legend entry. If there are none, the
collection returned is empty.

### Syntax

object.**GetLegendEntryClasses( )**

### Elements

**object**

Required. The **ThematicClassificationService** object.

### Return Type

***DataType***:**GMCollection**\
Description: The **GMCollection** holds a collection of
**ThematicClass** objects.

### Remarks

The **LegendEntry** property must be set before calling this method.
