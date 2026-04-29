# Execute Method

### Description

The **Execute** method creates the '*\<rootname\>\_pre.sql* ' file for
creating feature class or query tables. This method exports the
attributes and geometry of the input recordset to the target output
files '\<*rootname*\>.ctl' and '\<*rootname\>.dat* ' files in the
specified folder. Only *displayable* attributes in the input recordset
are exported (for example, spatial key fields are not exported). In
addition, this method creates '*\<rootname\>\_post.sql* ' for populating
Oracle metadata table and GM metadata tables.

The service can be interrupted using the **RecordProcessed** event. When
the export operation is interrupted, the service completes the export of
the current record being processed and generates all of the output
files.

### Syntax

object.**Execute( )**

### Elements

**object**

Required. The **ExportToOracleObjectService** object.

### Return Value

***DataType***: void\
***Description:***

### Remarks
