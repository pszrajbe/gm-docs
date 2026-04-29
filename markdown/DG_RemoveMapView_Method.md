# RemoveMapView Method

### Description

The **RemoveMapView** method removes a view from the list of views in
which the current geometry is displayed.

### Syntax

object.**RemoveMapView(*MapView*)**

### Elements

**object**

Required. The **GeometryPlacementService** object.

**MapView**

***I/O***: Input ***R/O:*** Required ***DataType:***\
***Description***: The Map View to be removed.

### Return Value

***DataType***: Long\
***Description***:

*Error_InvalidMap View* Failure to set a valid Map View

*Failure* Failure of some underlying service (such as **CreateObject**)

*Success* Success

*Error*\_*InvalidMap* *ViewParameter* The Map View passed in is invalid

*Error*\_*Map* *ViewNotAdded*

### Remarks
