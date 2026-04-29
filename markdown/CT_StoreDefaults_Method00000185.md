# StoreDefaults Method

### Description

The **StoreDefaults** method stores the user interface settings of the
control within a session. It stores the following name/value pairs as
session preferences in the given **PreferenceSet** object:

Name:=\"\<callerID\>SelectedType\"\
Name:=\"\<callerID\>ConnectionName\"\
Name:=\"\<callerID\>SelectedItem\"\
Name:=\"\<callerID\>CategoryName\"

where \<callerID\> is passed in by the caller. In all cases, Storage:=
gmSessionPreference. The category name preference set has been added in
support of categories. This preference set is stored only when the
selected item is from categories (determined by SelectedType).

For example, consider that the caller is the **GeometryValidation**
command (assume an ID of \"GVC\") and that MyConnection.MyRoads is
currently the selected item on the control. When the command calls this
method, the following are added to the **PreferenceSet** object:

Name:= \"GVCSelectedType\"\
Value:= gmtvimgConnection\
\
Name:= \"GVCConnectionName\"\
Value:= \"MyConnection"\
\
Name:= \"GVCSelectedItem\"\
Value:= \"MyRoads"

If MyRoads has been categorized under "Transportation.Roads" category
and has been selected from the categories rather than from a connection,
the following entries are made in the preference set:

Name:=\"GVCSelectedType\"\
Value:=gmtvimgCategory\
\

Name:=\"GVCCategoryName\"\
Value:=\"Transportation\^Roads\"\

Name:=\"GVCSelectedItem\"\
Value:= \"MyRoads\"

### Syntax

object.**StoreDefaults (*callerID, PreferenceSet*)**

### Elements

**object**

Required. The **GMFeatureComboboxInput** object.

**callerID**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description***: A string identifying the command calling this method.

**PreferenceSet**

***I/O:*** Input ***R/O:*** Required ***DataType:*** PreferenceSet
object\
***Description***: The **PreferenceSet** object to which to append the
control settings.

### Remarks

When the items selected are either from \"Queries" or \"Reference
Features,\" the \"\<CallerID\>ConnectionName\" and
\"\<CallerID\>CategoryName\" preferences are not defined (or, if already
defined, their values are cleared). The \"\<CallerID\>SelectedItem\" has
the name of the selected node, and \"\<CallerID\>SelectedType\" has
either *gmtvimgQueries* or *gmtvimgReferenceFeatures*. When the
\"\<CallerID\>SelectedType\" is *gmtvimgQueries*, then the
\"\<CallerID\>SelectedTypeQueryFolder\" is populated with the parent
QueryFolder, either Queries or \"Attached Data\" (or the corresponding
localized string).
