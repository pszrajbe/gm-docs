# AddMapView Method

### Description

The **AddMapView** method associates the **EventServer** object with a
Map View. This association allows events (such as a mouse double click)
occurring in the Map View to be recognized by the **EventServer** object
and processed through the **EventControl** object. Therefore, the
**AddMapView** method requires an **EventServer** object and a dispatch
pointer to the **GMMapView** object as inputs.

### Syntax

object.**AddMapView(*NewMapviewDispatch, EventServer*)**

### Elements

**object**

Required. The **EventControl** object.

**NewMapviewDispatch**

***I/O***: Input ***R/O:*** Required ***DataType:*** GMMapviewObject\
***Description:*** The dispatch pointer to the **GMMapView** object.
This pointer is available through the **GMMapView**.**Dispatch**
property.

**EventServer**

***I/O***: Input ***R/O:*** Required ***DataType:*** EventServer object\
***Description:*** The **EventServer** object being associated to the
**GMMapView** object.

### Remarks

Because the **GMMapView** object is placed on a form as a custom
control, the **Dispatch** property must be referenced in order for the
**AddMapView** method to recognize the **GMMapView** object.

The **EventControl** object does not support named arguments.
