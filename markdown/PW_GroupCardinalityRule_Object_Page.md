# GroupCardinalityRule Object

The **GroupCardinalityRule** object provides cardinality validation of a
feature instance's associations. The rule is located under the feature
object, and it validates that the number of associations for the parent
feature is within the minimum and maximum values based on the specified
association role kind.

### Supported Interfaces

The **GroupCardinalityRule** object supports the following interface:

- [**GRule
  Interface**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GRule_Object.htm)

The **Validate** method returns True if the number of features related
to the feature is greater than or equal to the minimum associations\'
value and less than or equal to the maximum associations\' value. The
number of features associated with the feature class is determined by
testing all association role classes to see if they are the kind
specified by the gmgcrcAssociationRoleKind property, and, if so, by
summing the number of features associatied in each matching association
role.
