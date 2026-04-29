# FitSelectedObjects Method

### Description

The **FitSelectedObjects** method finds the MBR of the
**MapSelectedObjects** collection, and fits the MBR to the Map Window.
It then performs the zoom out operation based on the input *zoomFactor*.
If zoomFactor is less than or equal to 1.0, no zoom out operation will
be performed. If there is no object in **MapviewSelectedObjects**
collection this method returns without error.

### Syntax

object.**FitSelectedObjects(*zoomFactor*)**

### Elements

**object**

Required. The **GMMapview** object.

**zoomFactor**

***I/O:***Input ***R/O:*** Required ***DataType:*** double\
***Description***: The zoomFactor to be used to perform zoom out
operation after fit.

### Remarks

This method does not automatically repaint the Map View screen.
Therefore, use the **Refresh** method to display the modified Map View.
