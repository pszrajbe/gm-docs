# RestoreDefaults Method

### Description

The **RestoreDefaults** method is used for restoring previously stored
user interface settings of the control. This method attempts to get the
following names from the given **PreferenceSet** object and set the
corresponding values on the control:

Name= \"\<callerID\>LocatorColor\"\
Name= \"\<callerID\>Locatorlinestyle\"\
Name= \"\<callerID\>LocatorWidth\"\
Name= "\<callerID\>DisplayBox"\
Name= "\<callerID\>DisplayCrossHairs"\
Name= "\<callerID\>DataWindow"\
Name= "\<callerID\>ShowDescBox"\
Name= "\<callerID\>AutoAdv"\
Name= "\<callerID\>AutoSelect"\
Name= "\<callerID\>DisplayLocatorinAllOtherWindows"\
Name= "\<callerID\>FitandZoomoutPercent"\
Name= "\<callerID\>ZoomFactor"\
Name= "\<callerID\>ActiveQueue"\
Name= "\<callerID\>DisplayLocatorinQEWindow"\
Name= "\<callerID\>ClearQELegend"\
Name= "\<callerID\>DisplayItemCount"\
Name= "\<callerID\>ModifyOtherWindowViews"\
Name= "\<callerID\>QEWindowViewMode"

where \<callerID\> is passed in by the caller. In all cases, Storage =
*gmpUser*.

### Syntax

object.**RestoreDefaults(*callerID, PreferenceSet*)**

### Elements

**object**

Required. The **GMQueuedEditControl** object.

**callerID**

***I/O***: Input ***R/O***: Required ***DataType***: String***\
Description***: An identifying string that is passed in by the caller.

**PreferenceSet**

***I/O***: Input ***R/O***: Required ***DataType***: **PreferenceSet*\
Description***: A **PreferenceSet** object from which to restore the
control\'s current user interface settings.

### Return Value

None

### Remarks
