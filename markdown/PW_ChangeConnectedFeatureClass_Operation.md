# ChangeConnectedFeatureClass Operation

This object uses the ChangeFeatureClass operation to perform all of the
default processing. It adds the following additional behavior:

The guideline for determining whether associations are maintained---or,
if they are created and deleted as the result of an edit---is based on
whether the edit results in a change of location for any of the vertices
of the features that are being edited. If the edit results in such a
change of location, associations to other features may be created or
deleted (based on the Connected Feature Rule defined for the association
role class with the respective feature). If the edit does not result in
such a change of location, existing associations to other features are
maintained. Therefore, the ChangeConnectedFeatureClass operation will
maintain existing associations.

All features that were associated to the original feature and have an
association role with the new feature created by the operation will be
associated, even if the association is not valid according to the rules.

If you choose not to delete the original feature, the original feature
and the newly created feature may have the same features associated to
them.

This operation can be customized by writing a custom event handler
object that responds to the events of the
[**CustomChangeFeatureClassAdvisor**](DG_CustomChangeFeatureClassAdvisor_Object.htm)
interface.
