# MergeConnectedFeatures Operation

The MergeConnectedFeatures operation uses the MergeFeatures operation to
perform all of the default processing. It adds the following additional
behavior:

- The guideline for determining whether associations are
  maintained---or, if they are created and deleted as the result of an
  edit---is based on whether the edit results in a change of location
  for any of the vertices of the features that are being edited. If the
  edit results in such a change of location, associations to other
  features may be created or deleted (based on the Connected Feature
  Rule defined for the association role class with the respective
  feature). If the edit does not result in such a change of location,
  existing associations to other features are maintained. Therefore, the
  MergeConnectedFeatures operation will maintain existing associations.
- All features that were associated to the features before merging are
  reassociated to the merged feature even if the association is not
  valid according to the rules. It is possible that feature(s) that had
  valid associations to the features to be merged may be invalid after
  the merge. For example, a valve with an origin to endpoint association
  that was located at the shared endpoint of two pipes would be
  associated to the merged pipe, but would not be at an endpoint and
  therefore would be invalid.

This operation can be customized by writing a custom event handler
object that responds to the events of the
[**CustomMergeFeaturesAdvisor**](DG_CustomMergeFeaturesAdvisor_Object.htm)
interface.
