# BeforeLegendEntryChange Event

### Description

The **BeforeLegendEntryChange** event is called before a legend entry
has been changed. The event is passed the legend entry object that will
be changed and the type of change, and it returns a value that indicates
whether or not the action should occur.

### Syntax

object\_**BeforeLegendEntryChange (*objLegendEntry, shChangeType,
bCancel*)**

### Elements

**object**

Required. The **Legend** object.

**objLegendEntry**

***I/O***: Input ***R/O***: Required ***DataType***: LegendEntry\
***Description***:

**shChangeType**

***I/O***: Input ***R/O***: Required ***DataType***: Integer\
***Description***:

**bCancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***:

### Remarks

If the *cancel* argument is True, cleanup of the event must occur in the
*Before* event. The corresponding *After* event is not called. In
addition, all subsequent *Before* events are not called. The *Before*
events that were called before the *Before* event that returned a
*cancel* of True have their *After* events called with the *cancel*
arguments set to True.

The possible set of values available for the *ChangeType* parameter
indicate the following:

gmlectAll - 1 - All properties may have changed.\

gmlectDisplayMode - 13 - Display mode property has changed.\

gmlectLocatable - 12 - Locatable property has changed.\

gmlectDisplayScaleRange - 14 - Display scale range property has
changed.\

gmlectGeometryFieldName - 2 - Geometry field name property has changed.\

gmlectRecordset - 3 - Recordset property has changed.\

gmlectStyle - 4 - Style property has changed.\

gmlectStatus - 10 - Status of the legend entry has changed.\

gmlectRecordsetStatus - 6 - Recordset status has changed.\

gmlectRecordsetContent - 7 - Recordset content has changed.\

gmlectPropertySet - 8 - The contents of the PropertySet object have
changed.\

gmlectName - 9 - The name of the LegendEntry has changed.\

gmlectSelected - 11 - Designates when an item is selected.\

gmlectUnitType - 5 - Unit type has changed.\
