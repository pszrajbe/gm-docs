# InsertConnectedLine Operation

This object uses the InsertFeatureOperation object to perform all of the
default processing. It adds the following additional behaviors:

- When either the first or last vertex is placed, the following occurs:
  - This object finds all feature classes defined in the feature's
    association role classes with a ConnectedFeature rule having its
    ConnectionType persistable property value set to
    *gmcfrctEndpointToOrigin*.
  - If the vertex is not snapped to a feature from one of the feature
    classes found in the previous step and more than one feature class
    was found, this object displays a popup menu of all the feature
    classes found in the previous step. The names displayed on the popup
    menu for these feature classes depend on whether or not the feature
    classes are placed in categories. Specifically, if a feature class
    is not in a category, the feature class name in the database is
    displayed on the popup menu. Otherwise, if the feature class is in a
    category, the name of the feature class from the category is
    displayed on the popup menu. If the feature class has been placed
    into more than one category, the first category found that contains
    the feature class is used. When the node list popup menu is
    displayed, the following prompt appears: "Select a point feature to
    place. ESC to skip point placement." If you select a point feature
    from the list, this operation inserts a new instance of the selected
    feature class at the vertex. You can also choose not to place any
    nodes by pressing ESC to dismiss the menu, or by selecting the first
    entry in the node list popup menu: "Skip point placement". If there
    is one and only one associated feature class, it is automatically
    placed if the "Enable automatic node placement" option is checked on
    the operation properties control. If the option is unchecked, the
    node list is displayed with two entries: "Skip point placement," and
    the associated feature to place. By default, Enable automatic node
    placement is checked.
  - If the linear feature is valid and its last vertex snaps to a
    feature from one of the feature classes found in the first step,
    this object ends digitizing at that point, and inserts the linear
    feature.
- If a vertex snaps to an AFM feature from a feature class that is not
  defined in the feature's association role classes, and if the snapped
  feature class has one or more association role classes that are
  defined with feature classes that are also defined in the feature's
  association role classes, the following occurs:
  - If only one of the common association role classes has a
    ConnectedFeature rule with its ConnectionType persistable property
    value set to *gmcfrctEndpointToOrigin*, the following occurs:
    - If Enable automatic node placement is checked on the operation
      control, a new instance of the common feature class found in the
      previous step is automatically inserted at the vertex.
    - If Enable automatic node placement is not checked on the operation
      control, this object displays a popup menu of the common feature
      class node found in the previous step. If you select the single
      point feature node from the list, this operation automatically
      inserts a new instance of the selected feature class at the
      vertex. You can also choose not to place this node by pressing ESC
      to dismiss the menu, or by selecting the first entry in the node
      list popup menu: "Skip point placement."
    - This object ends digitizing at that point, and inserts the
      feature.
  - If more than one of the common association role classes has a
    ConnectedFeature rule with its ConnectionType persistable property
    value set to *gmcfrctEndpointToOrigin*, the following occurs:
    - 
    - This object displays a popup menu of all the common feature
      classes found in the previous step, and inserts a new instance of
      the selected common feature class at the vertex. You can also
      choose not to place any node by pressing ESC to dismiss the menu,
      or by selecting the first entry in the node list popup menu: "Skip
      point placement."
    - This object ends digitizing at that point, and inserts the
      feature.
- Uses the linear feature class's operation of type *gmotAssociate* to
  create associations to all of the features that can be associated and
  were snapped to during digitizing. If the feature being inserted has
  an association role of connection rule type
  *gmcfrctEndpointToEndpoint* with any linear feature that touches this
  feature, this association will be established only if no commonly
  associated node feature classes can be found.
- Begins digitizing a new linear feature at the end vertex of the linear
  feature that was just inserted unless there is a node feature located
  at this end vertex that belongs to an associated feature class having
  a maximum cardinality of 1 with the linear feature that was just
  inserted. If such a node feature exists, the new linear feature will
  not start at this end vertex; instead, you are prompted to place the
  start point of a new linear feature.

This operation can be customized by writing a custom event handler
object that responds to the events of the
[**CustomInsertFeatureAdvisor**](PW_CustomInsertFeatureAdvisor_Objec.htm)
interface.
