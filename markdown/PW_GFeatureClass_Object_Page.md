# GFeatureClass Object

A Feature Class defines how a feature appears to the user and what a
user can do with the feature. A Feature Class consists of a collection
of attributes, operations, event handlers, rules, and association roles.
The Feature Class defines the set of features it contains, and each
feature satisfies certain constraints defined by the Feature Class. In
database terms, a Feature Class can be seen as a table or a view on the
underlying database. The Feature Class provides the capability to
traverse across the set of features. Feature Classes can also inherit
from other Feature Classes.

### Supported Interfaces

The **GFeatureClass** object supports the following interfaces:

- [**GFeatureClass Interface¹**](PW_GFeatureClass_Object.htm)

- **GTableDef Interface**

- [**GInheritance Interface**](PW_GInheritance_object.htm)

- [**GPersist Interface**](PW_GPersist_Object.htm)

### Persistable Properties

The following table describes the persistable properties of the
**GFeatureClass** object. The properties are exposed through the
**GPersist** interface via the **GPersistData** object and through the
**GPersist** interface via the **PropertyDefinitions** property.

  ---------------------------- --------------------- -------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Property Name**            **Data Type**         **Required**   **Comments**
  gmfcAssociationRoleClasses   vbArray \| vbObject   No             Sets or returns an array of **GAssociationRoleClass** objects.
  gmfcAttributeClasses         vbArray \| vbObject   No             Sets or returns an array of **GAttributeClass** objects.
  gmfcEventHandlers            vbArray \| vbObject   No             Sets or returns an array of **GEventHandler** objects.
  gmfcOperationClasses         vbArray \| vbObject   No             Sets or returns an array of **GOperationClass** objects.
  gmfcRuleClasses              vbArray \| vbObject   No             Sets or returns an array of **GRuleClass** objects.
  gmfcFeatureClassName         vbString              Yes            Sets or returns a string, which specifies the name of the feature class.
  gmfcIsAbstract               vbBoolean             No             Indicates whether or not the Feature Class is abstract. It cannot be set to True if there is not a corresponding table with the same name as the feature class. The default value is False.
  ---------------------------- --------------------- -------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

¹Note that the collection objects returned from all objects underneath a
feature class include within themselves inherited items. The persistable
arrays do not contain these inherited items.
