# SplitConnectedFeature Operation

The SplitConnectedFeature operation uses the SplitFeature operation to
perform all of the default processing. It adds the following additional
behaviors:

- The guideline for determining whether associations are
  maintained---or, if they are created and deleted as the result of an
  edit---is based on whether the edit results in a change of location
  for any of the vertices of the features that are being edited. If the
  edit results in such a change of location, associations to other
  features may be created or deleted (based on the Connected Feature
  Rule defined for the association role class with the respective
  feature). If the edit does not result in such a change of location,
  existing associations to other features are maintained. Therefore, the
  SplitConnectedFeature operation will maintain existing associations.

- Features that were spatially connected and associated to the original
  feature are reassociated to the appropriate new feature(s). Features
  that were associated to the original feature but not spatially
  connected are reassociated to one of the new features that was created
  by the split (based on spatial proximity). The SplitConnectedFeature
  operation does not enforce rules when making the association. A
  previously associated point feature is reassociated to the nearest new
  feature that is created by the split. For a previously associated
  linear feature or areal feature, the projected distances from each of
  its vertices to the closest point on each of the new features created
  by the split is calculated to determine which new feature to
  associate. The diagram below shows that the associated linear feature
  is reassociated to the New Feature A.

  ![](split1.gif){vspace="0" hspace="0" border="0"}

- If point features that have association roles with the feature that is
  being split exist at the split locations but are not currently
  associated, the SplitConnectedFeature operation associates them to the
  new features based on the association roles of the new features.

- If a linear feature is being split, a popup menu that displays all of
  the features that have an association role of connection rule type
  *gmcfrctEndpointToOrigin* with the original feature is shown to let
  you place nodes at the split points. The names displayed on the popup
  menu for these feature classes depend on whether or not the feature
  classes are placed in categories. If a feature class is not in a
  category, the feature class name in the database is displayed on the
  popup menu. Otherwise, the name of the feature class from the category
  is displayed on the popup menu. If the feature class has been placed
  into more than one category, the first category that is found that
  contains the feature class is used. The popup menu is shown only once,
  and the instances of the feature class that are selected from the node
  list are placed at all of the split points that do not already have a
  node. When the node list is displayed, the following prompt appears:
  "Select a point feature to place. ESC to skip point placement." You
  can also choose to not place any nodes by pressing ESC to dismiss the
  menu, or by selecting the first entry in the node list popup menu,
  which is "Skip point placement." There is an option on the operation
  control that lets you skip the display of popup menu and place the
  node automatically if the node list contains only a single feature
  class. By default, Enable automatic node placement is checked.

- If a linear feature is being split that has an association role of
  connection rule type *gmcfrctEndpointToEndpoint* with itself, this
  association is established only you choose not to place nodes at the
  split points.

This operation can be customized by writing a custom event handler
object that responds to the events of the
[**CustomSplitFeatureAdvisor**](DG_CustomSplitFeatureAdvisor_Object.htm)
interface.
