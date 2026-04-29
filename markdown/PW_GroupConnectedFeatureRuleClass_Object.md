# GroupConnectedFeatureRuleClass Object

A **GroupConnectedFeatureRuleClass** is a rule that states the spatial
connectivity that a linear feature must have with other associated
features within many specified feature classes. The group connected
feature rule class can be added to a linear feature class object. The
rule has two purposes. First, it provides the ability to specify the
minimum and maximum number of spatially connected associated features at
end points. This is not an enforced constraint. Second, it provides
validation for the rule to make sure that it meets the rule's
definition.

### Supported Interfaces

The **GroupConnectedFeatureRuleClass** object supports the following
interfaces:

- [**GRuleClass**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GRuleClass_Object.htm)

- [**GPersist**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GPersist_Object.htm)

### Persistable Properties

The following properties exist in the **GroupConnectedFeatureRuleClass**
object as a part of the
[**GPersistData**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GPersistData_Object.htm)
interface:

  ---------------------------- --------------- -------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Property Name**            **Data Type**   **Required**   **Comments**
  gmgcfrcRuleClassName         vbString        Yes            Sets or returns a string that represents the name of the rule class.
  gmgcfrcRuleClassType         vbString        Yes            Returns a string that represents the type of rule class. This is internal to the rule class and may not be set. The default value is \"GroupConnectedFeature.\"
  gmgcfrcMinAssociations       vbLong          Yes            Sets or returns the minimum number of related features that must exist at the end points to satisfy this rule. The value must be \>= 0 and \<= gmgcfrcMaxAssociations.
  gmgcfrcMaxAssociations       vbLong          Yes            Sets or returns the maximum number of related features at the end points that can exist to satisfy this rule. The value must \>= gmgcfrcMinAssociations.
  gmgcfrcAssociationRoleKind   vbString        No             Sets or returns the kind of association role class to which this cardinality rule applies. The **IsKindOf** method on the **GInheritance** interface of the **AssociationRoleClass** is used to determine this.
  ---------------------------- --------------- -------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
