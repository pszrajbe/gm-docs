# GetRevisionSets Method

### Description

The **GetRevisionSets** method returns a recordset of the information
about revision sets contained in the GDOSYS.LTT_REVISION_SETS table. If
specified, *AttributeFilter* filters the list of revision sets returned.
If specified, the *RevisionSetTypes* parameter can be used to specify
whether the user wants all, open, or retired revision sets returned. The
*RevisionSetTypes* parameter has the following values: gtmOpen(1),
gtmClosed(2), and gtmAll(3). Typically, commands will use this method to
get revision set information and to display it to users so users can
select revision sets.

### Syntax

object.**GetRevisionSets(*AttributeFilter, RevisionSetTypes*)**

### Elements

**object**

Required. The **Transaction** object.

**AttributeFilter**

***I/O:*** Input ***R/O:*** Optional ***DataType***: Variant\
***Description:*** Filters the information returned based on some
user-desired condition, of type String. (For example,
Owner=\"COWBOY/TAIKMAN\" would only return revision sets created by
TAIKMAN on Machine COWBOY.)

**RevisionSetTypes**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Determines if the returning recordset should contain
revision sets that are open, retired, or both. See the **Remarks**
section for the values in *RevisionSetStatusConstants*.

### Return Value

***DataType:*** GRecordset\
***Description:*** A recordset containing the information in the
GDOSYS.LTT_REVISION_SETS table.

### Remarks

***RevisionSetStatusConstants*** is an enum containing the following
values: gtmAll(3), gtmClosed(2), and gtmOpen(1). These values specify if
the returning recordset will contain revision sets that are actively
open, retired, or both. By default, the value is gtmOpen.

The recordset will be updateable; however, certain system-specific
fields will not be.
