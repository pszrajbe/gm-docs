# GetSymbolParameters Method

### Description

The **GetSymbolParameters** method returns a two-dimensional array of
property name and property type pairs. The number of rows in the array
dictates the number of parameters. The first column of the array
contains a variant of type BSTR, and the second column of the array
contains a variant of type LONG. The first column contains the name of
the parameter, which when set on the style causes the symbol server to
use the value of that property to override a component in the symbol.
The second column contains the variant type of the parameter.

### Syntax

object.**GetSymbolParameters(*strSymbolName*)**

### Elements

**object**

Required. The **SymbolFileProperties** object.

**strSymbolName**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***:

### Return Value

***DataType***: Variant\
***Description***:

### Remarks

Currently, only the SVG symbol server supports parametric symbols and it
only supports a text type. The source must be set prior to retrieving
the parameters. If no parameters exist, the variant returned is of type
VT_EMPTY.
