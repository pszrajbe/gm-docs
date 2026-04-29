# AFM Customization Overview

AFM currently documents three types of objects that can be created and
added to the system---Operations, Rules, and Event Handlers---although
any object type can be added. This section provides example
implementations of each of these three types of objects. Each Custom
object has a requirement to implement a certain set of objects and a
certain set of interfaces on those objects. For an Operation, the
implementer must create two objects. The first must implement the
**GOperationClass** and **GPersist** interfaces, and the second must
implement the **GOperation** interface. For a Rule, the implementer must
create two objects. The first must implement the **GRuleClass** and
**GPersist** interfaces, and the second must implement the **GRule**
interface. For an EventHandler, the implementer must create a single
object with a **GEventHandler** and **GPersist** interface.

Once the objects have been created, the user must register those objects
in the metadata storage for AFM. Once registered, the objects are
available to be picked using the right mouse capability in the Feature
Model Command.

In addition, each of the object types may have a definition control if
additional persistable properties need to be supplied. If the control is
supplied, it must support the **GDefinitionControl** interface, and the
ProgID of the control must be supplied as a **GPersist** property on
each of the object types.
