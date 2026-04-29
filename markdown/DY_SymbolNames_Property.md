# SymbolNames Property

### Description

The **SymbolNames** property returns a variant containing an array of
symbol names (array of strings). If the source is a multi-symbol
renderer, each name in the source is returned. If the source is not a
multi-symbol renderer, the variant returned is of type VT_EMPTY.

### Syntax

object.**SymbolNames**

### Elements

**object**

Required. The **SymbolFileProperties** object.

### DataType

Read-Only Array of strings

### Remarks

The source must be set prior to retrieving the names.
