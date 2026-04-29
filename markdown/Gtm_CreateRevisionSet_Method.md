# CreateRevisionSet Method

### Description

The **CreateRevisionSet** method creates a new revision set. There are
several optional parameters. The procedure returns a Long that
represents the revision set ID associated with the revision set created.
An entry is added to the GDOSYS.LTT_REVISION_SETS table. This table
contains information about all the open and retired revision sets (such
as time created and retired, owner, description, name, ID, and status).

### Syntax

Object.**CreateRevisionSet(*RevisionSetName, RevisionSetDescription,
RevisionSetOwner, IsOptimistic, IsRefreshed, ValidFromDate,
ValidUntilMode, ValidUntilDate, CaptureMode, RevisionSetParent*)**

### Elements

**Object**

Required. The **Transaction** object.

**RevisionSetName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** Name of the revision set. This must be unique in the
list of open revision sets.

**RevisionSetDescription**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Description of the revision set, of type String. (For
example, two-lane roads repaved in fall of 2000.)

**RevisionSetOwner**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Lets you define an owner for the revision set who is
different from the database user (of type String). One example is to
populate the field with the machine and login of the user creating the
revision set. (For example, COWBOY/TAIKMAN.)

**IsOptimistic**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Boolean\
***Description:*** When set to True, indicates that the revision set
should be optimistic; when set to False, indicates that the revision set
will be pessimistic. The default value is False.

**IsRefreshed**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Boolean\
***Description:*** When set to True, indicates that the revision set is
automatically refreshed with changes that are committed to its parent
revision set by other revision sets. When set to False, indicates that
the revision set will not refresh with changes in its parent revision
set until the user manually refreshes the revision set. The default
value is True. **Note**: Auto-refreshed revision sets can only have
auto-refreshed child revision sets.

**ValidFromDate**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Date parameter that specifies the start date for the
Valid Time range. This value sets the start date of the Valid Time range
when the revision set is made active. This date also is used as the
as-of date for the Valid Time filter.

**ValidUntilMode**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The mode that indicates whether the end date for the
Valid Time range is set to a user-specified date or the end date remains
unset (that is, valid until modified). This value sets the end date of
the Valid Time range when the revision set is made active. See the
[ValidTimeConstants](Gtm_ValidTimeConstants.htm) for a list of possible
values.

**ValidUntilDate**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Date parameter that specifies the end date for the
Valid Time range. This parameter must be populated if the
*ValidUntilMode* is set to *gtmValidUntilSpecifiedDate*. This value sets
the end date of the Valid Time range when the revision set is made
active.

**CaptureMode**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Long parameter that specifies the Valid Time capture
mode. The capture mode determines when the Valid Time information is
captured for inserts, edits, and deletes. This value sets the Valid Time
capture mode when the revision set is made active. See the
[ValidTimeCaptureModeConstants](Gtm_ValidTimeCaptureModeConstants.htm)
for a list of possible values.

**RevisionSetParent**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Name of the parent revision set. If not specified,
this defaults to the LIVE state. If specified, this must be an existing
revision set name, or \"LIVE.\" This value is case sensitive and is
limited to 30 characters.

### Return Value

***DataType:*** Long\
***Description:*** The method returns the revision set ID associated
with the revision set just created.
