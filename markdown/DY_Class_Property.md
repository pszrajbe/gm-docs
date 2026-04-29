# Class Property

### Description

The **Class** property specifies the value/definition/criteria of the
thematic class, which varies based on the **ClassType**. As a result,
there is a limited amount of parsing.

### Syntax

object.**Class**

### Elements

**object**

Required. The **ThematicClass** object.

### DataType

Read-Write VARIANT

### Remarks

A **ClassType** value of *gmtcctUniqueValue* contains the value in the
variant property. A **ClassType** value of *gmtcctRange* contains an
array of two values, which represent the starting and ending values of
the range. If the **ClassType** is *gmtcctOther*, the value is ignored,
and the *ClassifyLegendEntry* method interprets the value correctly
based on the other **ThematicClass** objects of the collection.
