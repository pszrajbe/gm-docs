# TransitionInterval Property

### Description

The **TransitionInterval** property returns the length of time to
display/use the animation.

### Syntax

object.**TransitionInterval**

### Elements

**object**

Required. The **AnimationProperty** object.

### DataType

Read-Write Long

### Remarks

The unit for the time interval is milliseconds. The minimum time
interval is 50 milli-seconds and any value less than this will be
changed to this value. The maximum time allowed is the maximum integer
value. Negative values are not honored but are treated as 50
milli-seconds.
