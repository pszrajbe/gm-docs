# ConnectedFeatureRule Object

The **ConnectedFeatureRule** object provides connectivity validation of
an association role's associated features. The rule is located under the
association role object, and it validates that the associated features
for an association role are geometrically connected to the parent
feature in accordance with the connected feature type.

### Supported Interfaces

The **ConnectedFeatureRule** object supports the following interface:

- [**GRule**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GRule_Object.htm)

The **Validate** method returns True if the spatial connectivity between
associated features are consistent with the connection type.
