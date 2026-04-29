# SetValidTimeCaptureMode Procedure

### Description

The **SetValidTimeCaptureMode** procedure sets the current Valid Time
capture mode.

See [**GTM Package**](Gtm_GTMPackage_Object.htm#validtimep) for more
information about *Valid Time*.

### Syntax

**GTM.SetValidTimeCaptureMode(*CaptureMode*)**

### Elements

**CaptureMode**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** INTEGER\
***Description:*** The capture mode determines when Valid Time
information for a particular feature is updated.

The possible values are:

- 1 -- Capture Valid Time information for inserts, deletes, and updates.
  (Default)
- 2 -- Capture Valid Time information for inserts and deletes.
- 3 -- Capture Valid Time information for inserts only.
