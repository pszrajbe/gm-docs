# GAttributeClass Object

Attribute Classes are grouped together by a Feature Class. The Attribute
Class describes the contents of a Feature Class. The Attribute Class can
be seen as a column definition in the underlying database. The Attribute
Class can contain operations, event handlers, and rules. An Attribute
Class can also inherit from other Attribute Classes of an inherited
Feature Class.

### Supported Interfaces

The **GAttributeClass** object supports the following interfaces:

- [**GAttributeClass Interface**](PW_GAttributeClass_Object.htm)

- **GField**

- [**GInheritance Interface**](PW_GInheritance_object.htm)

- [**GPersist Interface**](PW_GPersist_Object.htm)

### Persistable Properties

The following table describes the persistable properties of the
**GAttributeClass** object. The properties are exposed through the
**GPersist** interface via the **GPersistData** object and through the
**GPersist** interface via the **PropertyDefinitions** property.

  ------------------------ --------------------- -------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Property Name**        **Data Type**         **Required**   **Comments**
  gmacEventHandlers        vbArray \| vbObject   No             Sets or returns an array of **GEventHandler** objects.
  gmacAttributeClassName   vbString              Yes            Sets or returns a string corresponding to the Attribute Class name. If the string matches a field name of the Feature Class\'s Table, the Attribute Class is data bound; otherwise, it is abstract.
  gmacOperationClasses     vbArray \| vbObject   No             Sets or returns an array of **GOperationClass** objects.
  gmacPickList             vbObject              No             Sets or returns a **GPickList** object.
  gmacRuleClasses          vbArray \| vbObject   No             Sets or returns an array of **GRuleClass** objects.
  ------------------------ --------------------- -------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
