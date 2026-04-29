# AddMapView Method

### Description

The **AddMapView** method adds an additional view to the list of views
in which the current geometry is displayed.

### Syntax

object.**AddMap View(*Map View*)**

### Elements

**object**

Required. The **GeometryPlacementService** object.

**Map View**

***I/O***: Input ***R/O:*** Required ***DataType:***

### Return Value

***DataType:*** Long\
***Description:***

0 - *Error_InvalidMap View* - Failure to set a valid Map View

1 - *Failure* - Failure of some underlying service (such as
**CreateObject**)

2 - *Success* - Success

3 - *Error_InvalidMap ViewParameter* - The Map View passed to it is
invalid

4 - *Error_Map ViewAlreadyAdded*

### Remarks

Note that the current geometry is always displayed in the view specified
by the **mapview** Property. The **AddMapView** method allows the
current geometry to be displayed in additional views. This method does
not need to be used if the geometry is only displayed in one view.

The view specified in the **mapview** property should not be sent to the
**AddMapView** method, Instead, the geometry to displays automatically.
