# InsertConnectedPoint Operation

The InsertConnectedPoint operation uses the InsertFeature operation to
perform all of the default processing. It adds the following additional
behavior:

- Uses the point feature class's operation of type *gmotAssociate* to
  create associations to all of the features that can be associated and
  which were snapped to during digitizing.

This operation can be customized by writing a custom event handler
object that responds to the events of the
[**CustomInsertFeatureAdvisor**](PW_CustomInsertFeatureAdvisor_Objec.htm)
interface.
