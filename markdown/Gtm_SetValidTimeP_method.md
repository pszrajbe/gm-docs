# SetValidTime Procedure

### Description

The **SetValidTime** procedure sets the start and end date information
for the current Valid Time range. The Valid Time range is used to
populate a feature's Valid Time start and end dates when they are
created or modified. The *ValidFrom* parameter is also used to set the
Valid Time filter. The Valid Time filter determines which instance of a
feature is seen through the views.

See [**GTM Package**](Gtm_GTMPackage_Object.htm#Validtimep) for more
information about *Valid Time*.

### Syntax

**GTM.SetValidTime(*ValidFrom, ValidUntil*)**

### Elements

**ValidFrom**

***I/O:*** Input ***R/O:*** Required ***DataType:*** DATE\
***Description:*** Date parameter that specifies the start date for the
Valid Time range. This date also is used as the as-of date for the Valid
Time filter.

**ValidUntil**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** DATE\
***Description:*** Date parameter that specifies the end date for the
Valid Time range. This parameter can be NULL, which indicates that the
Valid Time range extends infinitely. When modifying a feature, a blank
end date indicates that the feature\'s end date is not set until it is
subsequently edited. The default value is NULL.
