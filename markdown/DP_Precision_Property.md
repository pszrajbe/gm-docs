# Precision Property

### Description

The **Precision** property sets or returns the precision with which the
result is to be displayed (if a floating field), according to the rules
defined by the GeoMedia client metadata system.

### Syntax

object.**Precision**

### Elements

**object**

Required. The **FunctionalAttribute** object.

### DataType

Read-Write Long

### Remarks

If the value can have a display precision as a part of its output
format, the value of this property can be set to determine that
precision. The default value depends on the following data types:

  ------------------------- --------------------
            **Data Type**   **Default format**
            gdbBoolean      0
            gdbByte         0
            gdbInteger      0
            gdbLong         0
            gdbSingle       4
            gdbDouble       6
            gdbCurrency     2
            gdbDate         0
            gdbText         0
  ------------------------- --------------------
