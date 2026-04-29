# LinkageTypes Property

### Description

This property, an array of longs, specifies the type of each database
linkage to be exported. Any numeric value in the range of 0-8 is valid.

The default value is 0.

The valid linkage types are as follows:

0: Oracle 1: XBASE 2: RIS

3: INGRES 4: SYBASE 5: ODBC

6: INFORMIX 7: DBASE 8: DMRS.

### Syntax

object.**LinkageTypes**

### Elements

**object**

Required. The **ExportToDesignFileService** object.

### DataType

Read-Write Variant (VT_ARRAY \| VT_I4)

### Remarks

Valid Variant type is an array of Longs.

If the **LinkageTypes** property is not set, then the service object
adds all the attribute linkages as Oracle-type linkages.
