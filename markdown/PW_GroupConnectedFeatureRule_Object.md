# GroupConnectedFeatureRule Object

The **GroupConnectedFeatureRule** object provides spatial connectivity
validation at each end of a linear feature's associated features. The
rule is located under the feature class object, and it validates the
number of geometrically connected features (within many specified
feature classes) at each end.

### Supported Interfaces

The **GroupConnectedFeatureRule** object supports the following
interface:

- [**GRule**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GRule_Object.htm)

The **Validate** method returns True if the number of associated
features at the end points is greater than or equal to the minimum
association\'s value and less than or equal to the maximum value. The
number of associated features at the end points is determined by testing
all association role classes to see if they are the kind specified by
the *gmgcfrcAssociationRoleKind* property with a valid ConnectionType
(*gmcfrcEndPointToOrigin*, *gmcfrcEndPointToEndPoint*, or
*gmcfrcEndPointToBoundary*), and, if so, by summing the number of
associated features at the end points in each matching association role.
