# UpdateSnappedFeature Operation

The UpdateSnappedFeature operation provides all of the default
processing that is currently supplied by the GeoMedia Professional
\"break and maintain coincidence\" functionality. It performs no AFM
behavior, such as creating associations.

Break and maintain coincidence behavior honors the options set on the
Placement and Editing tab of the options dialog from the application.
When a break occurs, this operation uses the snapped feature class's
assigned Properties operation to set property values on the two new
features. If the snapped feature class is not an AFM feature class, the
default Properties operation is used.

This operation can be customized by writing a custom event handler
object that responds to the events of the
[**CustomUpdateSnappedFeatureAdvsr**](PW_CustomUpdateSnappedFeatureAdvsr.htm)
object.
