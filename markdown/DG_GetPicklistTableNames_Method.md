# GetPicklistTableNames Method

### Description

The **GetPicklistTableNames** method returns a list of picklist table
names created by the ExportToSQLServerService during a call to the
Execute method. This is used by the Export command to add the
corresponding entries in the Import.bat file for any picklist
definitions created.

### Syntax

object.**GetPicklistTableNames( PicklistNames, clear )**

### Elements

**object**

Required. The **ExportToSQLServerService** object.

**PicklistNames**

***I/O***: Output ***R/O***: Required ***DataType***: VARIANT (array of
strings)

***Description***: This is the list of picklist table names that the
service created for during the Execute method.

**clear**

***I/O***: Input ***R/O***: Required ***DataType***: BOOLEAN

***Description***: Flag to tell service whether to clear the list of
picklist names after returning it. True clears the list of names. False
does not clear the list.

### Return Value

***DataType***: void

### Remarks
