# ExpressionRuleClass Object

The **ExpressionRuleClass** is a generic rule that allows the user to
define an expression that evaluates to true or false. As the rule is
generic, the purpose of the rule is to give validity to the feature
instance or association role. The rule is only for validation and is not
used as a constraint.

### Supported Interfaces

The **ExpressionRuleClass** object supports the following interfaces:

- [**GRuleClass**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GRuleClass_Object.htm)

- [**GPersist**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GPersist_Object.htm)

### Persistable Properties

The following properties exist in the **ExpressionRuleClass** object as
a part of the
[**GPersistData**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GPersistData_Object.htm)
interface:

  -------------------- --------------- -------------- ------------------------------------------------------------------------------------------------------------------------------------------------------
  **Property Name**    **Data Type**   **Required**   **Comments**
  gmcrcRuleClassName   vbString        Yes            Sets or returns a string that represents the name of the rule class.
  gmcrcRuleClassType   vbString        Yes            Returns a string that represents the type of rule class. This is internal to the rule class and may not be set. The default value is \"Expression.\"
  gmcrcExpression      vbString        Yes            Sets or returns the expression to evaluate to determine if the rule was satisfied. The value must be a valid expression.
  -------------------- --------------- -------------- ------------------------------------------------------------------------------------------------------------------------------------------------------
