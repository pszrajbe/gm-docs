# CardinalityRuleClass Object

The **CardinalityRuleClass** is a rule that states the number of
relationships that a feature can have with features within a specified
feature class. The cardinality rule class can be added to an association
role class object. The rule has two purposes. First, it provides the
ability to specify the minimum and maximum number of connections between
a feature and features within a feature class based on a specific
association role class. This is not an enforced constraint, but could be
used by operations to govern their behavior. Second, it provides
validation for the rule to make sure that it meets the rule\'s
definition.

### Supported Interfaces

The **CardinalityRuleClass** object supports the following interfaces:

- [**GRuleClass
  Interface**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GRuleClass_Object.htm)

- [**GPersist
  Interface**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GPersist_Object.htm)

### Persistable Properties

The following properties exist in the **CardinalityRuleClass** object as
a part of the **GPersistData** object.

  ---------------------- --------------- -------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Property Name**      **Data Type**   **Required**   **Comments**
  gmcrcRuleClassName     vbString        Yes            Sets or returns a string that represents the name of the rule class.
  gmcrcRuleClassType     vbString        Yes            Returns a string that represents the type of rule class. This is internal to the rule class and may not be set. The default is \"Cardinality.\"
  gmcrcMinAssociations   vbLong          Yes            Sets or returns the minimum number of related features that must exist to satisfy this rule. The value must be \>=0.
  gmcrcMaxAssociations   vbLong          Yes            Sets or returns the maximum number of related features that can exist to stay within the boundaries of the rule. Note that the maximum number must be greater than or equal to the minimum number. The value must be \>=0.
  ---------------------- --------------- -------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
