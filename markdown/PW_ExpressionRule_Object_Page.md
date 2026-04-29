# ExpressionRule Object

The **ExpressionRule** object is a generic mechanism for determining
whether a feature or association role is valid by using an Expression.
The Expression is exposed in other areas of the product to include
functional attributes and functional styles. Note that the Expression
must return true if the feature or association role is valid and false
if not.

### Supported Interfaces

The **ExpressionRule** object supports the following interface:

- [**GRule
  Interface**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GRule_Object.htm)

The **Validate** method returns true if the expression defined by this
rule on parent feature or association role returns true. Otherwise it
will return false.
