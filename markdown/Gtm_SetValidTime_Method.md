# SetValidTime Method

### Description

The **SetValidTime** method sets the start and end date information for
the current *Valid Time* range. The Valid Time range is used to populate
a feature's Valid Time start and end dates when they are created or
modified. The *ValidFromDate* parameter is also used to set the Valid
Time filter, which determines which instance of a feature is seen
through the views.

See the [**Transaction
Object**](Gtm_GeoMediaTransactionManager_Objec.htm) for more information
about *Valid Time*.

### Syntax

object.**SetValidTime(*ValidFromDate, ValidUntilMode, ValidUntilDate*)**

### Elements

**object**

Required. The **Transaction** object.

**ValidFromDate**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** The start date for the current Valid Time range.
Also, the as-of date used for the Valid Time filter.

**ValidUntilMode**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The mode that indicates whether the end date for the
Valid Time range is set to a user-specified date or remains unset
(meaning valid until modified). See [ValidTime
Constants](Gtm_ValidTimeConstants.htm) for a list of possible values.

**ValidUntilDate**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Date parameter that specifies the end date for the
Valid Time range. This parameter must be populated if the
*ValidUntilMode* is set to *gtmValidUntilSpecifiedDate*.
