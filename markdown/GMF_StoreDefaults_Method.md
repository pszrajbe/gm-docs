# StoreDefaults Method

### Description

The **StoreDefaults** method is used for storing user interface settings
of the control within a session. This method stores the following
name/value pairs as user preferences in the given **PreferenceSet**
object:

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

object.**StoreDefaults(*callerID, PreferenceSet*)**

### Elements

**object**

Required. The **GMQueuedEditControl** object.

**callerID**

***I/O***: Input ***R/O***: Required ***DataType***: String***\
Description***: An identifying string that is passed in by the caller.

**PreferenceSet**

***I/O***: Input ***R/O***: Required ***DataType***: **PreferenceSet*\
Description***: A **PreferenceSet** object in which to store the
control\'s current user interface settings.

### Return Value

None

### Remarks
