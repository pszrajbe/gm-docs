# RemoveMapView Method

### Description

The **RemoveMapView** method breaks the association between a
**GMMapView** object and an **EventServer** object. As a result, events
occurring in the Map View that are handled by the **EventServer** object
are no longer recognized.

### Syntax

object.**RemoveMapView(*MapviewDispatch*)**

### Elements

**object**

Required. The **EventControl** object.

**MapviewDispatch**

***I/O***: Input ***R/O:*** Required ***DataType:*** GMMapview object\
***Description:*** The dispatch pointer to the **GMMapView** object to
remove. This pointer is available through the **GMMapView**.**Dispatch**
property.

### Remarks

Because the **GMMapView** object is placed on a form as a custom
control, the **Dispatch** property must be referenced in order for the
**RemoveMapView** method to recognize the **GMMapView** object.

The **EventControl** object does not support named arguments.
