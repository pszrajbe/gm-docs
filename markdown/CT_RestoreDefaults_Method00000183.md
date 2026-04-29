# RestoreDefaults Method

### Description

The **RestoreDefaults** method restores previously stored user interface
settings of the control. It attempts to get the following names from the
given **PreferenceSet** object and to set the corresponding values on
the control:

\"\<callerID\>SelectedType\"\
\"\<callerID\>SelectedItem\"

If SelectedType value = gmtvimgConnection, then
\"\<callerID\>ConnectionName\" is extracted; else if SelectedType value
= gmtvimgCategory, then \"\<callerID\>CategoryName\" is extracted.

For example, consider that the caller is the **GeometryValidation**
command (assume an ID of \"GVC\") and that **MyConnection.MyRoads** was
the last persisted item. When the command calls this method, the
following properties are extracted from the preference set and are used
to set the selected item on the underlying control:

SelectedType = gmtvimgConnection\
ConnectionName = \"MyConnection\"\
SelectedItem = \"MyRoads\"

Or, if \"Transportation.Roads.MyRoads\" was the last persisted item
(where \"Transportation.Roads\" is the category plus subcategory name),
the following properties are extracted and used to set the current
selection on the underlying control:

SelectedType = gmtvimgCategory\
CategoryName = \"Transportation\^Roads"\
SelectedItem = \"MyRoads\"

If this method finds no name/value pairs associated with the given ID,
the control settings are set to the original defaults.

### Syntax

object.**RestoreDefaults (*callerID, PreferenceSet*)**

### Elements

**object**

Required. The **GMFeatureComboboxInput** object.

**callerID**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description***: A string that identifies the command that calls this
method.

**PreferenceSet**

***I/O:*** Input ***R/O:*** Required ***DataType:*** PreferenceSet
object\
***Description***: The **PreferenceSet** object from which to retrieve
the control settings.

### Remarks

When the items selected were either from \"Queries\" or \"Reference
Features\", the \"\<CallerID\>ConnectionName\" and
\"\<CallerID\>CategoryName\" preferences may not be present or may have
empty strings. The \"\<CallerID\>SelectedItem\" has the name of the
selected node, and \"\<CallerID\>SelectedType\" has either
*gmtvimgQueries* or *gmtvimgReferenceFeatures*. When the
\"\<CallerID\>SelectedType\" is *gmtvimgQueries*, then the
\"\<CallerID\>SelectedTypeQueryFolder\" is the parent QueryFolder,
either Queries or \"Attached Data\" (or the corresponding localized
string).

Calling this method also refreshes the control contents.
