# RepetitionType Property

### Description

The **RepetitionType** property lets you specify how to process the
animation components contained within the collection. The processing
moves forward through the collection until it reaches the end of the
collection. If the **RepetitionFactor** is greater than one, it either
cycles back to the beginning element (*gmgroRepetitionTypeCycle*) or it
moves backward through the components until it reaches the first one and
then it starts over (*gmgroRepetitionTypeOscillate*).

### Syntax

object.**RepetitionType**

### Elements

**object**

Required. The **AnimationProperties** object.

### DataType

RepetitionTypeConstants

### Remarks

The possible values are:

- *gmgroRepetitionTypeCycle* = 0
- *gmgroRepetitionTypeOscillate* = 1

The default value of the property is *gmgroRepetitionTypeCycle*.

If the **RepetitionFactor** is one and the **RepetitionType** is
*gmgroRepetitionTypeCycle*, the animation goes to the end of the cycle
and stops on the last value. If the **RepetitionFactor** is one and the
**RepetitionType** is *gmgroRepetitionTypeOscillate*, the animation goes
from beginning to end and then from the end to the beginning. So the
final values for each type are different.
