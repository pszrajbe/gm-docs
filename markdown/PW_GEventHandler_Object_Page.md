# GEventHandler Object

An Event Handler is invoked when an event in the feature model occurs.
The **GEventHandler** object enables a programmer to do processing
before and/or after an event occurs in the feature model. The
**GFeatureClass**, **GAttributeClass**, and **GAssociationRoleClass**
objects support events. In addition, the **GOperationClass** object may
also support events, but it is not required to. The feature class,
attribute class, and association role class objects all have
well-defined event interfaces, while the operation class has an
interface that will vary based on the operation type. Examples of events
are inserting a feature, creating a relationship between two features,
deleting features, and so forth.

**Note**: This object is only an abstract representation of a real
object. In reality, there may be many different kinds of
**GEventHandler** objects. This section identifies the required
properties and supported interfaces that any **GEventHandler** object
must have, regardless of what kind it actually is.

### Supported Interfaces

The **GEventHandler** object supports the following interfaces:

- [**GEventHandler Interface**](PW_GEventHandler_Object.htm)

- Source interface (Examples: FeatureClassEvents, AttributeClassEvents,
  and so forth)

- [**GPersist Interface**](PW_GPersist_Object.htm)

### Persistable Properties

The event handler only has a single well-known persistable property. All
other properties for an event handler will vary based on the specific
event handler object.

  ---------------------- --------------- -------------- -------------------------------------------------------------------------
  **Property Name**      **Data Type**   **Required**   **Comments**
  gmehEventHandlerName   vbString        Yes            Sets or returns a string that represents the name of the event handler.
  ---------------------- --------------- -------------- -------------------------------------------------------------------------
