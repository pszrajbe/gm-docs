# ExecutePrint Method

### Description

The **ExecutePrint** method prints a Data View. This method has the
following optional arguments: the preference set, the output file name,
and progress/interrupt dialog

### Syntax

object.**ExecutePrint(*\[preferenceSet\], \[outFile\],
\[interruptDialog\]*)**

### Elements

**object**

Required. The **GMDataview** object.

**preferenceSet**

***I/O:*** Input ***R/O:*** Optional ***DataType:***
Variant(VT_DISPATCH)\
***Description:*** The pointer to a preference set that contains the
print set up. This argument uses the Print.xxx keys located in the
registry under
HKCU\\Software\\Intergraph\\GeoMedia\\\<version\>\\PreferenceSet. These
are typically set using the Page Setup command.

**outFile**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant(VT_BSTR)\
***Description:*** The output file name.

**interruptDialog**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant(VT_BOOL)\
***Description:*** The flag to diplay the progress/interrupt dialog.

### Remarks
