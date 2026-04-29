# Format Property

### Description

The **Format** property sets or gets the manner in which to display the
field data. Acceptable values for this property vary depending on the
data type of the referenced field (can be returned by the
**FieldProperty.FieldType** property). Acceptable values for this
property are as follows:

**Field Type Value**

Character "" or "Hypertext"

Memo "" or "Hypertext"

Boolean \"True/False,\" \"Yes/No,\" \"On/Off,\" or
\"CustomPositive/CustomNegative\" where \"CustomPositive\" is a
user-definable word for a **True** value and \"CustomNegative\" is a
user-definable word for a **False** value

Date "Date,\" "Time,\" and "Date/Time"

Currency "General Number,\" "Currency,\" "Percent,\" "Standard,\" or
"Fixed"

Number "General Number,\" "Fixed,\" "Percent,\" "Currency,\" or
"Standard"

### Syntax

object.**Format**

### Elements

**object**

Required. The **FieldProperty** object.

### DataType

Read-write String

### Remarks
