# GroupCardinalityRuleClass Object

The **GroupCardinalityRuleClass** is a rule that states the number of
relationships that a feature can have with features within many
specified feature classes. The group cardinality rule class can be added
to a feature class object. The rule has two purposes. First, it provides
the ability to specify the minimum and maximum number of connections
between a feature and features of many other feature classes based on a
grouping of association role classes. This is not an enforced
constraint, but could be used by operations to govern their behavior.
Second, it provides validation for the rule to make sure that it meets
the rule\'s definition.

### Supported Interfaces

The **GroupCardinalityRuleClass** object supports the following
interfaces:

- [**GRuleClass
  Interface**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GRuleClass_Object.htm)

- [**GPersist
  Interface**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GPersist_Object.htm)

### Persistable Properties

The following properties exist in the **GroupCardinalityRuleClass**
object as a part of the **GPersistData** object.

  --------------------------- --------------- -------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Property Name**           **Data Type**   **Required**   **Comments**
  gmgcrcRuleClassName         vbString        Yes            Sets or returns a string that represents the name of the rule class.
  gmgcrcRuleClassType         vbString        Yes            Returns a string that represents the type of rule class. This is internal to the rule class and may not be set. The default is \"GroupCardinality.\"
  gmgcrcMinAssociations       vbLong          Yes            Sets or returns the minimum number of related features that must exist to satisfy this rule. The value must be \>=0.
  gmgcrcMaxAssociations       vbLong          Yes            Sets or returns the maximum number of related features that can exist to stay within the boundaries of the rule. Note that the maximum number must be greater than or equal to the minimum number. The value must be \>=0.
  gmgcrcAssociationRoleKind   vbString        No             Sets or returns the kind of association role class that this cardinality rule applies to. The **IsKindOf** method on the **GInheritance** interface of the **GAssociationRoleClass** is used to determine this. If no value is assigned to this property, all **GAssociationRoleClasses** underneath the **GFeatureClass** will be evaluated.
  --------------------------- --------------- -------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
