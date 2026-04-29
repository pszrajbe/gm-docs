# ConnectedFeatureRuleClass Object

A **ConnectedFeatureRuleClass** is a rule that states the spatial
connectivity that a feature must have with other features. The connected
feature rule class can be added to an association role class object. The
rule has two purposes. First, it provides the ability to specify the
spatial connectivity between associated features . This is not an
enforced constraint, but could be used to govern the behavior of
placement and editing operations. Second, it provides a means of
validating features against the feature model to ensure that their
spatial connectivity with other features conforms to the rule's
definition.

### Supported Interfaces

The **ConnectedFeatureRuleClass** object supports the following
interfaces:

- [**GRuleClass**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GRuleClass_Object.htm)

- [**GPersist**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GPersist_Object.htm)

### Persistable Properties

The following properties exist in the **ConnectedFeatureRuleClass**
object as a part of the
[**GPersistData**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GPersistData_Object.htm)
interface:

  ---------------------------------------------------------------------------- --------------- -------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------
  **Property Name**                                                            **Data Type**   **Required**   **Comments**
  gmrcRuleClassName                                                            vbString        Yes            Sets or returns a string that represents the name of the rule class.
  gmrcRuleClassType                                                            vbString        Yes            Returns a string that represents the type of rule class. This is internal to the rule class and may not be set. The default value is "ConnectedFeature."
  [gmcfrcConnectionType](PW_ConnectedFeatureRuleConnectionTypeConstants.htm)   vbLong          Yes            Sets or returns the connection type (spatial connectivity type) that associated features must have to satisfy this rule.
  gmcfrcMaintainCoincidence                                                    vbBoolean       Yes            Sets or returns whether associated feature must maintain coincidence with the feature.
  gmcfrcSegmentArcs                                                            vbBoolean       Yes            Sets or returns whether associated feature must segment the arc feature.
  gmcfrcIgnoreZforValidation                                                   vbBoolean       Yes            Sets or returns whether connectivity between associated features will be validated in the XY plane only (Z values will be ignored).
  ---------------------------------------------------------------------------- --------------- -------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------
