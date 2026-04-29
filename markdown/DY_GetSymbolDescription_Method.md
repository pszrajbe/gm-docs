# GetSymbolDescription Method

### Description

The **GetSymbolDescription** method returns a description for the
specified symbol. If the source is not a multi-symbol renderer, the
symbol name parameter is an empty string.

### Syntax

object.**GetSymbolDescription(*strSymbolName*)**

### Elements

**object**

Required. The **SymbolFileProperties** object.

**strSymbolName**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***:

### Return Value

***DataType***: String\
***Description***:

### Remarks

The source must be set prior to retrieving the description. If no
description exists for a specified symbol, the string returned is \"\".
