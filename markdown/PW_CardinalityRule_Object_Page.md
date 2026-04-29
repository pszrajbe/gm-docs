# CardinalityRule Object

The **CardinalityRule** object provides cardinality validation of an
association role's associated features. The rule is located under the
association role object, and it validates that the number of associated
features for an association role is within the minimum and maximum
values.

### Supported Interfaces

The **CardinalityRule** object supports the following interface:

- [**GRule
  Interface**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GRule_Object.htm)

The **Validate** method returns True if the number of features related
to the parent feature of the association role is greater than or equal
to the minimum associations\' value and less than or equal to the
maximum associations\' value.
