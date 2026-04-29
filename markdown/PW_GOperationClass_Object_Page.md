# GOperationClass Object

An Operation Class is a behavior that is associated with a data-bound
object in the model. A data-bound object can have many Operation Classes
associated with it. Together with the intelligence provided by a
data-bound object, the Operation Classes specify all that an application
programmer can do with an object. There are three data-bound objects in
the model: features, attributes, and association roles. Examples of
feature operations are \"Delete,\" \"Update,\" \"Locate,\" and so forth.
Examples of attribute operations are \"Extend Geometry\" and \"Move
Geometry.\" Examples of association role operations are \"Associate\"
and \"Disassociate.\"

**Note**: This object is only an abstract representation of a real
object. In reality, there may be many different kinds of
**GOperationClass** objects. This section identifies the required
properties and supported interfaces that any **GOperationClass** object
must have, regardless of what kind it actually is.

### Supported Interfaces

The **GOperationClass** object supports the following interfaces:

- [**GOperationClass Interface**](PW_GOperationClass_Object.htm)

- [**GPersist Interface**](PW_GPersist_Object.htm)

### Persistable Properties

The operation class only has two well-known persistable properties. All
other properties for an operation class will vary based on the specific
operation class.

  ------------------------ --------------- -------------- ---------------------------------------------------------------------------
  **Property Name**        **Data Type**   **Required**   **Comments**
  gmocOperationClassName   vbString        Yes            Sets or returns a string that represents the name of the operation class.
  gmocOperationClassType   vbString        No             Returns a string that represents the type of operation class.
  ------------------------ --------------- -------------- ---------------------------------------------------------------------------
