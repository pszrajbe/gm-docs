# DataSourceDisplayString Property

### Description

The **DataSourceDisplayString** property specifies the fully qualified
connect string after the service connects to the data source. The
display string is stripped of any password information.

### Syntax

object.**DataSourceDisplayString**

### Elements

**object**

Required. The **AttachTableService** object.

### DataType

Read-only String

### Remarks

- This property is needed by users of the service to display connect
  information without jeopardizing the security of the data source or
  knowing the syntax of the Connect string.
- This property is initialized to the contents of the DataSource minus
  any password information. If DataSource has not been specified, it is
  left blank.
- It can be referenced after accessing **DataSourceTableNames** property
  or calling **Execute** method with incomplete or missing value for
  **DataSource** property.
