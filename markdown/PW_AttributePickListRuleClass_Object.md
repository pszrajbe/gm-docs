# AttributePickListRuleClass Object

An **AttributePickListRuleClass** is an object that can be added to any
**AttributeClass** object that has a PickList defined. The
**AttributePickListRuleClass** provides a means of validating feature
attributes against the PickList to ensure that attribute values are in
the PickList.

### Supported Interfaces

The **AttributePickListRuleClass** object supports the following
interfaces:

- [**GRuleClass**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GRuleClass_Object.htm)

- [**GPersist**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GPersist_Object.htm)

### Persistable Properties

The following properties exist in the **AttributePickListRuleClass**
object as a part of the
[**GPersistData**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GPersistData_Object.htm)
interface:

  ------------------- --------------- -------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------
  **Property Name**   **Data Type**   **Required**   **Comments**
  gmrcRuleClassName   vbString        Yes            Sets or returns a string that represents the name of the rule class.
  gmrcRuleClassType   vbString        Yes            Returns a string that represents the type of rule class. This is internal to the rule class and may not be set. The default value is "AttributePickList."
  ------------------- --------------- -------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------
