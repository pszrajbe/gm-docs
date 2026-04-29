# LineTypesFileName Property

### Description

The **LineTypesFileName** property specifies the .*lin* type file name
to be used for getting the line type names and their definitions to be
used during the export. This is not a required property. If this
property is not specified, the default line type CONTINUOUS is assumed,
and the service object proceeds to export the data. Setting this
property will populate the values in the **AvailableLineTypeNames**
read-only property.

### Syntax

object.**LineTypesFileName**

### Elements

**object**

Required. The **ExportToAutoCADService** object.

### DataType

Read-Write String

### Remarks
