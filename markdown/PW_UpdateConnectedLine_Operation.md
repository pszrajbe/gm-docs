# UpdateConnectedLine Operation

The UpdateConnectedLine operation uses the UpdateSnappedFeature
operation to perform all of the default processing. It adds the
following additional behaviors:

- Overrides the **UpdateSnappedFeatureOptions** object with the
  persistable property values from the association role's
  ConnectedFeature rule, if one exists.
- When a linear feature is broken, it performs the following behaviors:
  - Stores all of the original feature's associated features.
  - Checks at the break point location for a feature instance from a
    feature class that is defined in one of the snapped feature's
    association role classes with a ConnectedFeature rule that has a
    ConnectionType persistable property value of
    *gmcfrctEndpointToOrigin*. If a feature instance is found at the
    break point location, it is associated to both new features.
  - If no point feature instance is found at the break location, this
    operation determines all of the feature classes that are defined in
    the snapped feature's association role classes with a
    ConnectedFeature rule that has a ConnectionType persistable property
    value of *gmcfrctEndpointToOrigin*. If more than one associated
    feature class is found, the node list popup menu is displayed and
    the following prompt appears: "Select a point feature to place. ESC
    to skip point placement." The names displayed on the popup menu for
    these associated feature classes depend on whether or not the
    feature classes are placed in categories. Specifically, if a feature
    class is not in a category, the feature class name in the database
    is displayed on the popup menu. Otherwise, the name of the feature
    class from the category is displayed on the popup menu. If the
    feature class has been placed into more than one category, the first
    category found that contains the feature class is used. If you
    select a point feature from the list, this operation uses the
    selected feature class's assigned InsertFeature type of operation
    (or the InsertConnectedPointOperation object if no InsertFeature
    type of operation is assigned) to insert a new instance of that
    feature class at the break point, and then associates the new point
    feature to both new linear features. You can also choose not to
    place any nodes by pressing ESC to dismiss the menu, or by selecting
    the first entry in the node list popup menu: "Skip point placement."
    If there is one and only one associated feature class, it is
    automatically placed if the "Enable automatic node placement" option
    is checked on the operation properties control. If the option is
    unchecked, the node list is displayed with two entries: "Skip point
    placement" and the associated feature to place. By default, Enable
    automatic node placement is checked.
  - If the feature being inserted has an association role of connection
    rule type *gmcfrctEndpointToEndpoint* with the feature being broken,
    this association is established only if you choose not to place a
    node at the break point.
  - Attempts to associate all of the original feature's associated
    features to the two new features using their feature class's
    assigned *gmotAssociate* operation.

This operation can be customized by writing a custom event handler
object that responds to the events of the
[**CustomUpdateSnappedFeatureAdvsr**](PW_CustomUpdateSnappedFeatureAdvsr.htm)
object.
