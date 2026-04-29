# ClassType Property

### Description

The **ClassType** property specifies the type of value in the **Class**
property of this object.

### Syntax

object.**ClassType**

### Elements

**object**

Required. The **ThematicClass** object.

### DataType

Read-Write *enumClassType*

### Remarks

This property is used by the **ClassifyLegendEntry** method of the
**ThematicClassificationService**. The possible values are:

- *gmtcctUniqueValue* = 1
- *gmtcctRange* = 2
- *gmtcctOther* = 3
