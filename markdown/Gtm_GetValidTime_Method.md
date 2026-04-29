# GetValidTime Method

### Description

The **GetValidTime** method retrieves the start and end date information
for the current Valid Time range.

See the [**Transaction
Object**](Gtm_GeoMediaTransactionManager_Objec.htm) for more information
about *Valid Time*.

### Syntax

object.**GetValidTime(*ValidFromDate, ValidUntilMode, ValidUntilDate*)**

### Elements

**object**

Required. The **Transaction** object.

**ValidFromDate**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** The start date information for the current Valid Time
range.

**ValidUntilMode**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Long\
***Description:*** The mode that indicates whether the end date for the
Valid Time range is set to a user-specified date or whether it will
remain unset (valid until modified).

**ValidUntilDate**

***I/O:*** Output ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The end date information for the current Valid Time
range. Must be specified if the *ValidUntilMode* is set to
*gtmValidUntiSpecifiedDate*.

### Remarks

If the *ValidUntilMode* is set to *gtmValidUntilModified*, the
*ValidUntilDate* is NULL.
