# Format Property

### Description

The **Format** property sets or returns the format in which the result
is to be displayed, as defined by the GeoMedia client metadata system.

### Syntax

object.**Format**

### Elements

**object**

Required. The **FunctionalAttribute** object.

### DataType

Read/Write String

### Remarks

If the value can be formatted, the value of this property can be set to
determine the format of the value. The default value depends on the
following data types:

  ------------------------- --------------------
  **          Data Type**   **Default format**
            gdbBoolean      True/False
            gdbByte         General Number
            gdbInteger      General Number
            gdbLong         General Number
            gdbSingle       General Number
            gdbDouble       General Number
            gdbCurrency     Currency
            gdbDate         Date/Time
            gdbText          
  ------------------------- --------------------
