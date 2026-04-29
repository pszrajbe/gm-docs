# AttributeComparisonRuleClass Object

An **AttributeComparisonRuleClass** is a rule class that states whether
the value of an attribute of a feature is valid by the way it compares
to the value of an attribute in a related feature. The attribute
comparison rule class can be added to an association role class object.

### Supported Interfaces

The **AttributeComparisonRuleClass** object supports the following
interfaces:

- [**GRuleClass**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GRuleClass_Object.htm)

- [**GPersist**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GPersist_Object.htm)

### Persistable Properties

The following properties exist in the **AttributeComparisonRuleClass**
object as a part of the
[**GPersistData**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GPersistData_Object.htm)
interface:

  -------------------------------------------- --------------- -------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Property Name**                            **Data Type**   **Required**   **Comments**
  gmrcRuleClassName                            vbString        Yes            Sets or returns a string that represents the name of the rule class.
  gmrcRuleClassType                            vbString        Yes            Returns a string that represents the type of rule class. This is internal to the rule class and may not be set. The default value is "AttributeComparison."
  gmacrcFeatureAttributeName                   vbString        Yes            Sets or returns the name of the feature attribute whose value must satisfy the comparison operator against the related feature\'s attribute value.
  [gmacrcOperator](PW_OperatorConstants.htm)   vbString        Yes            Sets or returns the comparison operator that must be satisfied by the feature and related feature attributes.
  -------------------------------------------- --------------- -------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------
