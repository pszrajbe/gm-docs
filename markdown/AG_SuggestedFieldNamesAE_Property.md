# SuggestedFieldNames Property

### Description

The **SuggestedFieldNames** property returns an array of strings. The
strings are suggested source field names in priority order for the
address element in a database. They can be used to automatically detect
source field names in the GUI.

### Syntax

object.**SuggestedFieldNames**

### Elements

**object**

Required. The **AddressElement** object.

### DataType

Read-Only Variant

### Remarks

The returned variant contains an array of variants, each of which is
typed as a string (BSTR).
