# GTM Package

### Description

The **GTM** package is a group of Oracle PL/SQL procedures and functions
that let you implement workflows outside of the GeoMedia Professional
environment to take advantage of the long-term transaction capability
found in GeoMedia Professional. The **GTM** package interfaces with the
Oracle Workspace Management software. The Oracle Object LTT data server
also calls some of the **GTM** package procedures when performing
long-term transaction functionality if the **GTM** package is installed.

With **GTM** package, a PL/SQL package that lets GeoMedia transaction
management commands run in a SQL environment, running commands from
SQL\*Plus can increase performance because more of the process can be
offloaded to the server (in some cases, such as locking). The package is
not required for the GeoMedia transaction management commands to
operate; it just lets you run various GeoMedia transaction management
commands from SQL\*Plus or your own PL/SQL scripts. This is useful if
you are editing data outside the GeoMedia environment using either
SQL\*Plus or any other third-party tools.

#### Installing GTM Package

To install the package copy the following files from the *Common
Files\\Intergraph\\GeoMedia\\Scripts\\GTM* folder to a local folder:

- InstallGTMpkg.sql
- GTMPkgBody.pkg

In SQL\*Plus, connect as SYSTEM or as a user with DBA privileges, and
type the following at the SQL prompt:

\@installgtmpkg

Alternatively, from a command prompt change directory to *Common
Files\\Intergraph\\GeoMedia\\Scripts\\GTM* and run SQL\*Plus from there.

The package is installed in the GDOSYS metadata schema. Permissions to
use the package commands are automatically granted to PUBLIC.

The **GTM** package can be divided into four functional groups:
***Revision Set Management, View Management, Data Management***, and
***Conflict Resolution***. The procedures and function work essentially
the same as the corresponding transaction management commands in the
GeoMedia Professional framework.

#### Revision Set Management

The [**CreateRevisionSet**](Gtm_CreateRevisionSetP_method.htm) procedure
creates a revision set before editing data in SQL.

The [**RetireRevisionSet**](Gtm_RetireRevisionSetP_method.htm) procedure
retires a previously created revision after editing data in SQL.

The [**RefreshRevisionSet**](Gtm_RefreshRevisionSet_method.htm)
procedure refreshes an optimistic revision set that is not automatically
refreshed. The procedure applies any non-conflicting changes in the LIVE
state that have been committed by other revision sets since this
revision set was created or refreshed. This procedure updates the base
versions of the features that are refreshed. The new base versions are
the LIVE versions of the features that were brought into the revision
set.

#### View Management

The [**SetActiveRevisionSet**](Gtm_SetActiveRevisionSetP_method.htm)
procedure activates a previously created revision set. Calling the
**SetActiveRevisionSet** procedure with no revision set name sets the
active revision set to LIVE.

The [**GetActiveRevisionSet**](Gtm_GetActiveRevisionSetP_method.htm)
function returns the name of the active revision set.

The [**GetRevisionSetName**](Gtm_GetRevisionSetName_method.htm) function
returns the name of a revision set based on its ID.

The [**GetRevisionSetID**](Gtm_GetRevisionSetID_method.htm) function
returns the ID of a revision set based on its name.

The [**SetActiveDate**](Gtm_SetActiveDateP_method.htm) procedure creates
a temporal filter.

The [**GetActiveDate**](Gtm_GetActiveDateP_method.htm) function returns
the date that is used in the current temporal filter.

The [**IsTableSecure**](Gtm_IsTableSecureP_method.htm) function returns
TRUE if the specified table has been secured.

[[Valid Time Functions and Procedures]{.underline}]{#validtimep}

Valid Time lets you associate time ranges with each feature to indicate
the time in which the features are valid. A Valid Time range must be set
in order to govern which instances of a feature are seen through the
views. Also, the Valid Time range is used when features are inserted or
modified to determine the time range in which the new feature or
modification is valid.

The [**GetValidFrom**](Gtm_GetValidFrom_method.htm),
[**GetValidTimeCaptureMode**](Gtm_GetValidTimeCaptureModeP_method.htm),
and [**GetValidUntil**](Gtm_GetValidUntil_method.htm) functions and the
[**SetValidTime**](Gtm_SetValidTimeP_method.htm) and
[**SetValidTimeCaptureMode**](Gtm_SetValidTimeCaptureModeP_method.htm)
procedures are used to control the Valid Time functionality.

#### Data Management

If GeoMedia Professional detects that the data management procedures are
present, it uses them instead of processing on the client.

The [**CommitRevisionSet**](Gtm_CommitRevisionSet_method.htm) procedure
commits the active revision set. It is equivalent to the **Commit**
command in GeoMedia Professional.

The [**DiscardRevisionSet**](Gtm_DiscardRevisionSet_method.htm)
procedure discards the active revision set. It is equivalent to the
**Discard** command in GeoMedia Professional.

The [**LockRevisionSet**](Gtm_LockRevisionSet_method.htm) procedure
locks the active revision set. It is equivalent to the **Lock** command
in GeoMedia Professional.

The [**LogModifications**](Gtm_LogModifications_method.htm) procedure
turns off modification logging before locking a revision set. To
deactivate modification logging, set *LogMods* to False. To enable
logging, set *LogMods* to True. Deactivating logging before locking can
greatly increase performance.

The [**GetVersion**](Gtm_GetVersion_method.htm) function returns the
version of the package.

#### Conflict Management

If GeoMedia Professional detects that the conflict management procedures
are present, it uses them instead of processing on the client.

The
[**OptimisticRevisionSetsAllowed**](Gtm_OptimisticRevisionSetsAllowedP_method.htm)
procedure checks the Oracle Workspace Manager setting for CR_WORKSPACES
to determine if optimistic revision sets are allowed. The setting must
be set to DBMS_OPTIMISTIC_LOCKING to allow optimistic revision sets.

The
[**BeginConflictResolution**](Gtm_BeginConflictResolutionP_method.htm)
procedure starts a conflict resolution session for the given revision
set. This is needed to resolve conflicts that arise when the same
features have been edited by multiple revision sets and one revision set
commits the modifications back to the LIVE state. This procedure places
the revision set in a state in which only conflict resolution can occur.
The revision set is not available for committing or discarding until
**CommitConflictResolution** or **RollbackConflictResolution** is
called.

The [**ResolveConflicts**](Gtm_ResolveConflictsP_method.htm) procedure
selects the version of a feature that is in conflict with changes in the
LIVE state. A feature is in conflict if two or more revision sets modify
the feature, and at least one commits the changes back to the LIVE
state. When a feature in a revision set is in conflict, a successful
call to this procedure is necessary before any modifications to the
feature can be committed.

After the **ResolveConflicts** procedure is called, the
**CommitConflictResolution** procedure must be called to accept the
selection that was made, or the **RollbackConflictResolution** procedure
must be called to roll back the selections that were made.

The
[**CommitConflictResolution**](Gtm_CommitConflictResolutionP_method.htm)
procedure accepts the selections made by calls to the
**ResolveConflicts** procedure, and makes them permanent. Calling the
**CommitConflictResolution** procedure accepts the selections made by
the calls to **ResolveConflicts**, and places the revision set back in a
state where it can be used to make more modifications or can be
committed or discarded.

The
[**RollbackConflictResolution**](Gtm_RollbackConflictResolutionP_method.htm)
procedure rolls back all of the selections made by calls to the
**ResolveConflicts** procedure, which reverts the features back to being
in conflict. Calling the **RollbackConflictResolution** procedure
discards the selections made by the calls to **ResolveConflicts** and
places the revision set back in a state where it can be used to make
more modifications or can be committed or discarded.
