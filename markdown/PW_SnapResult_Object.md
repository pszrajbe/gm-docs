# SnapResult Object

### Description

**Note:** This object is used only with Advanced Feature Model (AFM)
add-on applications.

The **SnapResult** object provides a standard vehicle for passing
information obtained from the call to **AdvancedSnapService** used in
the Snap Operation to other operations and custom objects. With the
large number of output parameters returned from the
**AdvancedSnapService**, passing a single object containing the results
is more convenient. In the future---in the event that more information
is to be returned from the **AdvancedSnapService**---by passing this
information via an object, current objects using the Snap Operation and
InsertFeature Operation will not be as greatly affected.

### Remarks
