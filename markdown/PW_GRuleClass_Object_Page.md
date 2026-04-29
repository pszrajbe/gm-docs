# GRuleClass Object

A Rule Class is a law or set of laws to which a particular data-bound
object should adhere. Rules have two purposes. First, they provide a way
to validate the state of the model through their own validation logic.
Second, they provide laws/rules that the model can use when performing
operations or handling events to guarantee the integrity of the model.
Rules, like operations, are properties of a data-bound object.

**Note**: This object is only an abstract representation of a real
object. In reality, there may be many different kinds of **GRuleClass**
objects. This section identifies the required properties and supported
interfaces that any **GRuleClass** object must have, regardless of what
kind it actually is.

### Supported Interfaces

The **GRuleClass** object supports the following interfaces:

- [**GRuleClass Interface**](PW_GRuleClass_Object.htm)

- [**GPersist Interface**](PW_GPersist_Object.htm)

### Persistable Properties

The rule class only has a two well-known persistable properties. All
other properties for a rule class will vary based on the specific rule
class.

  ------------------- --------------- -------------- ----------------------------------------------------------------------
  **Property Name**   **Data Type**   **Required**   **Comments**
  gmrcRuleClassName   vbString        Yes            Sets or returns a string that represents the name of the rule class.
  gmrcRuleClassType   vbString        No             Returns a string that represents the type of rule class.
  ------------------- --------------- -------------- ----------------------------------------------------------------------
