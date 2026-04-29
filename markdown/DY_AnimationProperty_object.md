# AnimationProperty Object

### Description

The **AnimationProperty** object lets you define a variety of
animations. The **AnimationProperty** defines a single state of the
animation and how it transitions to the next animation state. The value
of the **AnimationProperty** behaves similarly to the **StyleProperty**
object in that you can provide a constant value or an expression. The
time length of a state is defined by the **TransitionInterval**
property, which defines how long it stays in its current state or
transitions to the next state. The **TransitionType** property dictates
how to transition from one state to another. The object can stay in its
current state until the time interval is up (and then move to the next
state), or it can smoothly transition from one state to another by
ramping the value (for example, from a red to a green color or from a
5mm to a 10mm size). Only certain properties can specify the option for
ramping. **AnimationProperty** objects are brought together using the
**AnimationProperties** collection object, which has additional rules
that influence the behavior of the animation.
