# AnimationProperties Object

### Description

The **AnimationProperties** object is an ordered collection that holds
**AnimationProperty** objects. The parent object of the
**AnimationProperties** collection is the **StyleProperty** object. The
**AnimationProperties** collection cannot be created as standalone
object, but is created internally by the **StyleProperty** object. Each
**AnimationProperty** in the collection represents a state in the
animation life cycle. The order in which the **AnimationProperty**
objects are processed is dictated by the collection order. The
collection object has two unique properties that influence the animation
process, which let you influence the processing order for each state
item in the animation. The collection can be processed/displayed
multiple times. The number of times to process the collection is
dictated by the **RepetitionFactor** property, and the pattern for
processing the collection is dictated by the **RepetitionType**. The
repetition types process the collection in a cycle: A B C A B C A B C,
or to go back and forth: A B C D C B A B C D C B A.
