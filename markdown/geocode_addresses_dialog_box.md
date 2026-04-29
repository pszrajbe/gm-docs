## Geocode Addresses Dialog Box {#t131924 .heading2}

The **Geocode Addresses** dialog box, accessed from the **Analysis \>**
**[Geocode
Addresses](geocoding_multiple_addresses.htm "Geocoding Multiple Addresses"){#h131925
.jumptemplate target="_self"}** command, lets you input the parameters
for performing address geocoding of an entire feature class, query,
categorized feature, or reference feature.

### Dialog Box Options {#dialog-box-options .heading3}

**Geocode addresses in**

Select a feature node from the drop-down list of all open connections,
queries, categories, and reference features. This list contains the
features of all types (including and especially nongraphic).

**Geocoding directory file**

Enter the geocoding directory file (XML) that has information for one or
more geocoding datasets. Type the directory and file or use the
**Browse** button to locate the file.

**Geocoding dataset**

Select the dataset name to geocode against from the drop- down list of
all the dataset names from the specified geocoding directory file.  If
there is more than one dataset, the additional item **\<By address
element\>** is added to the drop-down list, and the **Address element
name** option becomes enabled once the **\<By address element\>** item
is selected as the Geocoding dataset.

**Address element name**

Specify an address element whose corresponding attribute is used for
determining the geocoding dataset (that is, one field of the input
feature class/query defines the geocoding dataset name to be used to
switch between geocoding engines or instances of a geocoding engine).

**Input address format**

Select the address format supported by the selected geocoding dataset.
By default, the first input address format is selected. If **\<By
address element\>** is the selected dataset, this list is populated with
all the input address formats listed in the geocoding directory.

**Address attributes**

This grid displays the attributes that form the address elements of the
displayed source address definition.  The grid lets you easily specify
the mapping between the address elements of the source address
definition and the address attributes from the input feature
class/query.

**Address element**

This read-only column is populated with the address elements from the
specified input address format.

**Attribute name**

This read-write column is populated with all the attributes from the
input feature class/query that are of type Text, Memo, Byte, Integer, or
Long.  If the suggested field names are present in the input feature
class/query, the command populates this column with those names.
However, you can change the default values.

All the required address elements are displayed in bold and red font to
indicate that the address fields must be specified for all such address
elements. If **\<By address element\>** is chosen as the geocoding
dataset, the address element specified in the **Address element name**
drop-down list also is displayed in bold and red font on the grid. The
controls on the right-hand side are enabled only on a tab on this
control on the condition that you provide all the required fields.

**Attributes**

Click to open the **[Output
Attributes](output_attributes_dialog_box.htm "Output Attributes Dialog Box"){#h131073
.jumptemplate target="_self"}** dialog box and to select, rename, and
re-order the output attributes as necessary.

**Advanced**

Click to open the **[Advanced
Properties](advanced_properties_dialog_box.htm "Advanced Properties Dialog Box"){#h131926
.jumptemplate target="_self"}** dialog box and to change the minimum
match score and offset distance as necessary.

**Output geocoded points as query**

**Query name**

Change query name if another name is preferred.

**Description**

Enter a description for the query.

**Display geocoded points in map window**

Select this check box to display the results in a map window.

**Map window name**

Select the appropriate map window name.

**Style**

Click to define the display settings for the results in the map window.

**Display geocoded points in data window**

Select this check box to display the results in a data window.

**Data window name**

Select the appropriate data window name.
