# CustomDeleteFeatureAdvisor Object

### Description

**Note:** This object is used only with Advanced Feature Model (AFM)
add-on applications.

The **CustomDeleteFeatureAdvisor** object provides the events that let
you override or extend the behavior of the *DeleteFeature* operation
using a custom event handler.

This object is the mechanism through which an operation object of type
*DeleteFeature* communicates with a custom event handler object. This
object also implements the *CustomDeleteFeatureManager* interface, which
the operation object uses, mainly for raising events from this object to
a custom event handler object and for setting properties on the custom
advisor. The operation object can have multiple custom event handler
objects, and it communicates with each event handler object through a
separate **CustomDeleteFeatureAdvisor** object.
