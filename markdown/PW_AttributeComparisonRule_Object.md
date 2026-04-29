# AttributeComparisonRule Object

The **AttributeComparisonRule** object provides the ability to compare
an attribute value in one feature with an attribute value of a
related/associated feature for validation.

### Supported Interfaces

The **AttributeComparisonRule** object supports the following interface:

- [**GRule**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GRule_Object.htm)

The **Validate** method returns True if the feature attribute value
satisfies the comparison operator with the related feature attribute
value. If False, the *Reason* parameter returned on the **Validate**
method is, \"Attribute Comparison Error: The value of
\<FeatureClassName\>.\<FeatureAttributeName\> is not equal to
\<RelatedFeatureClassName\>.\<RelatedFeatureAttributeName\>.\"
