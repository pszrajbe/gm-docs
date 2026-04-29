# SetValidTimeCaptureMode Method

### Description

The **SetValidTimeCaptureMode** method sets the current Valid Time
capture mode.

See the [**Transaction
Object**](Gtm_GeoMediaTransactionManager_Objec.htm) for more information
about *Valid Time*.

### Syntax

object.**SetValidTimeCaptureMode(*CaptureMode*)**

### Elements

**object**

Required. The **Transaction** object.

**CaptureMode**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The capture mode determines when the Valid Time
information for a particular feature is updated. The possible values are
provided in
[ValidTimeCaptureModeConstants](Gtm_ValidTimeCaptureModeConstants.htm).
The default value for the capture mode is
*gtmCaptureForAllModifications*.

### Remarks
