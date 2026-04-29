# TransitionType Property

### Description

The **TransitionType** property returns the type of the animated values.
The **TransitionType** determines the transition from one value to
another.

### Syntax

object.**TransitionType**

### Elements

**object**

Required. The **AnimationProperty** object.

### DataType

Read-Write StyleTransitionTypeConstants

### Remarks

The **TransitionType** property can be one of the following types:

- *gmgroTransitionTypeStandard* = 0 -- displays the
  **AnimationProperty** value for the life of the
  **TransitionInterval**.
- *gmgroTransitionTypeRampValue* = 1 -- ramps the value of the current
  item to the value of the next item over the specified
  **TransitionInterval**. The number of ramps is determined by the total
  **TransitionInterval** divided by an internal ramp time interval.
- *gmgroTransitionTypeRampColor* = 2 -- ramps the value of the current
  item to the value of the next item over the specified
  **TransitionInterval**. The number of ramps is determined by the total
  **TransitionInterval** divided by an internal ramp time Interval.
