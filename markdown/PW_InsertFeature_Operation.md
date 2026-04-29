# InsertFeature Operation

The InsertFeature operation provides all of the default processing that
is currently supplied by the GeoMedia Professional **Insert Feature**
command. This operation is used for non-AFM feature classes. It performs
no AFM behavior, such as creating associations. The InsertConnectedLine
and InsertConnectedPoint operations use this operation.

This operation can be customized by writing a custom event handler
object that responds to the events of the
[**CustomInsertFeatureAdvisor**](PW_CustomInsertFeatureAdvisor_Objec.htm)
interface.
