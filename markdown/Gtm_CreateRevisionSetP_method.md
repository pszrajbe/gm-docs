# CreateRevisionSet Procedure

### Description

The **CreateRevisionSet** procedure creates a new revision set.

### Syntax

**GTM.CreateRevisionSet(*RevisionSetName, RevisionSetDescription,
RevisionSetOwner, AutoCommit, IsOptimistic, IsRefreshed,
DefaultValidFrom, DefaultValidUntil, DefaultVTCaptureMode,
RevisionSetParent*)**

### Elements

**RevisionSetName**

***I/O***: Input ***R/O***: Required ***DataType***: VARCHAR2\
***Description***: Name of the revision set. This must be unique in the
list of open revision sets.

**RevisionSetDescription**

***I/O***: Input ***R/O***: Optional ***DataType***: VARCHAR2\
***Description***: Description of the revision set. Default value is
NULL.

**RevisionSetOwner**

***I/O***: Input ***R/O***: Optional ***DataType***: VARCHAR2\
***Description***: Parameter that allows you to further qualify the
ownership of a revision set beyond the owning schema. Default value is
NULL.

**AutoCommit**

***I/O***: Input ***R/O***: Optional ***DataType***: Boolean\
***Description***: Determines if the procedure should call a database
commit or rollback after completing. If *AutoCommit* is set to True, the
procedure will call commit/rollback. If *AutoCommit* is set to False,
the user of the procedure will be responsible for calling
commit/rollback. Default value is True.

**IsOptimistic**

***I/O***: Input ***R/O***: Optional ***DataType***: Boolean\
***Description***: Boolean parameter that when set to True specifies
that the revision set should be optimistic. When set to False, the
revision set will be pessimistic. The default value is False.

**IsRefreshed**

***I/O***: Input ***R/O***: Optional ***DataType***: Boolean\
***Description***: Boolean parameter that when set to True specifies
that the revision set is automatically refreshed with changes that are
committed to its parent revision set state by other revision sets. When
set to False, the revision set will not refresh with changes in its
parent revision set until the user manually refreshes the revision set.
The default value is True. **Note**: Auto-refreshed revision sets can
only have auto-refreshed child revision sets.

**DefaultValidFrom**

***I/O***: Input ***R/O***: Optional ***DataType***: DATE\
***Description***: Date parameter that specifies the start date for the
Valid Time range. This value sets the start date of the Valid Time range
when the revision set is made active. This date is used also as the
as-of date for the Valid Time filter. The default value is SYSDATE.

**DefaultValidUntil**

***I/O***: Input ***R/O***: Optional ***DataType***: DATE\
***Description***: Date parameter that specifies the end date for the
Valid Time range. This parameter can be NULL which indicates that the
Valid Time range extends infinitely. When modifying a feature, a blank
end date indicates that the features end date are not set until it is
subsequently edited. This value sets the end date of the Valid Time
range when the revision set is made active. The default value is NULL.

**DefaultVTCaptureMode**

***I/O***: Input ***R/O***: Optional ***DataType***: Integer\
***Description***: Integer parameter that is used to specify the Valid
Time capture mode. The capture mode is used to determine when Valid Time
information is captured for inserts, edits, deletes, and updates. If
Valid Time is not captured for a particular modification, the feature\'s
existing Valid Time information remains the same. This value is used for
the Valid Time capture mode when the revision set is made active. The
possible values are:

- 1 -- Capture Valid Time information for inserts, deletes, and updates.
  (Default)
- 2 -- Capture Valid Time information for inserts and deletes.
- 3 -- Capture Valid Time information for inserts only.

**RevisionSetParent**

***I/O***: Input ***R/O***: Optional ***DataType***: VARCHAR2\
***Description***: Name of the parent revision set. If not specified,
this defaults to the LIVE state. If specified, this must be an existing
revison set name or \"LIVE.\" This value is case sensitive and is
limited to 30 characters. The default value is NULL.

### Remarks

*RevisionSetName* must be unique in the list of open revision sets. The
procedure calls the Oracle Workspace Management software to create a
workspace using the input revision set name. It also adds a row to the
LTT_REVISION_SETS table and assigns a unique ID to the new revision set.
