# BeforePropertyChange Event

### Description

The **BeforePropertyChange** event notifies listeners that the specified
property is about to change.

### Syntax

object\_**BeforePropertyChange(*propertyConstants, oldValue, newValue,
cancel*)**

### Elements

**object**

Required. The **GMMapview** object

**propertyConstants**

***I/O:*** Input ***R/O:*** Required ***DataType:***
*PropertyChangeConstants*\
***Description:***An enumerated type that specifies which **GMMapview**
property is about to change. The following enumerated types are
available:

- gmmvBackgroundColor = 1
- gmmvCustomCursorFileName = 2
- gmmvDefaultZ = 3
- gmmvLocateTolerance = 4
- gmmvMousePointer = 5
- gmmvPreservingMapScaleWhenResizing = 6
- gmmvSelectBehavior = 7
- gmmvSelectBehaviorConditions =8
- gmmvSelectBehaviorZoomFactor = 9
- gmmvZoomFactor = 10
- gmmvLegend = 11

**oldValue**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** Contains the value before the change.

**newValue**

***I/O:*** Input/Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** Contains the value to which the property will change.

**cancel**

***I/O:*** Input/Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Indicates whether or not this operation should be
terminated. A value of True indicates the event handler wishes to stop
this operation. A value of False indicates continuing with the
operation.
