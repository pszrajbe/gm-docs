# AfterPropertyChange Event

### Description

The **AfterPropertyChange** event notifies listeners that the specified
property has changed.

### Syntax

object\_**AfterPropertyChange(*propertyConstants, newValue, canceled*)**

### Elements

**object**

Required. The **GMMapview** object

**propertyConstants**

***I/O:*** Input ***R/O:*** Required ***DataType:***
*PropertyChangeConstants*\
***Description:***An enumerated type that specifies which **GMMapview**
property changed. The following enumerated types are available:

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

**newValue**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** Contains the current value of the property.

**canceled**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Indicates that the Property Change was terminated, so
it is necessary to clean up any unprocessed items.
