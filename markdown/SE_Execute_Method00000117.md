# Execute Method

### Description

The **Execute** method causes the **AttachTableService** object to
attach the external table (as specified by the **DataSourceTableName**
property). This creates a table definition using the **TargetTableName**
property, creates its metadata, and appends it to the TargetConnection's
database.

### Syntax

object.**Execute**

### Elements

**object**

Required. The **AttachTableService** object.

### Remarks

- When attaching a table from an ODBC database, the service does not
  validate the provided data source information for accuracy or
  completeness. Therefore, if the data source information is incomplete
  (sich as a blank or missing password), the **Execute** method may
  display a dialog box for selecting a Data Source or may provide the
  missing password.
- Invoking the **Execute** method consecutively without changing the
  **TargetTableName** property results in an error if the table has
  successfully been created in an earlier invocation.
- A default description is assigned to each attached table using the
  following format: "Attached table to \<DataSourceTableName\>" where
  \<DataSourceTableName\> is replaced by its respective property value.
- The **Execute** method uses the new **ExtendedPropertySet** extension
  on the Access Server's **GTableDef** object, "Connect" and
  "SourceTableName", to connect and attach to the external table.
