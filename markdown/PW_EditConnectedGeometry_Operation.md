# EditConnectedGeometry Operation

This object uses the EditGeometry operation to perform all of the
default processing. It adds the following additional behaviors:

- The guideline for determining whether associations are
  maintained---or, if they are created and deleted as the result of an
  edit---is based on whether the edit results in a change of location
  for any of the vertices of the features that are being edited. If the
  edit results in a such a change of location, associations to other
  features may be created or deleted (based on the Connected Feature
  Rule that is defined for the association role class with the
  respective feature). If the edit does not result in such a change of
  location, existing associations to other features are maintained.
  Therefore, the Spin and Edit Height edit types maintain existing
  associations. However, Delete Vertex, Move Vertex, Move Geometry, Edit
  Geometry, Rotate Feature, Delete Geometry, Trim Geometry, Extend
  Geometry and Partial Delete may create and delete associations based
  on the Connected Feature Rule.
- If the geometry of a feature is modified such that the feature's
  association to another feature is no longer valid based on the
  Connected Feature Rule, the invalid associated features are
  disassociated. However, if the association role contains no Connected
  Feature Rule, or, if the association violated the Connected Feature
  Rule before the geometry was modified, the association is maintained.
  This behavior is shown in the following edit types: Delete Vertex,
  Move Vertex, Move Geometry, Edit Geometry, Rotate Geometry, Delete
  Geometry, Trim Geometry, Extend Geometry and Partial Delete.
- If features that have association roles with the feature whose
  geometries are being edited exist at the end points or at the origins
  of the modified geometries, the EditConnectedGeometry operation
  associates them to the feature based on the association roles of the
  feature. This behavior is shown with the following edit types: Delete
  Vertex, Move Vertex, Move Geometry, Edit Geometry, Rotate Geometry,
  Trim Geometry, Extend Geometry, and Partial Delete.
- There is an option on the operation\'s control that lets you specify
  if the above behaviors are to be executed. If unchecked, no automatic
  association or disassociation occurs as a result of a feature\'s
  geometry\'s being modified. If checked, the above behaviors occur. By
  default, Enable automatic association/disassociation is checked.

This operation can be customized by writing a custom event handler
object that responds to the events of the
[**CustomEditGeometryAdvisor**](DG_CustomEditGeometryAdvisor_Object.htm)
interface.
