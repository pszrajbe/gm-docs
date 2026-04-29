## Find Address Options Dialog Box {#t131918 .heading2}

The **Find Address Options** dialog box, accessed from the **Analysis \>
Utilities** **[\> Find
Address](finding_an_address.htm "Finding an Address"){#h131919
.jumptemplate target="_self"}** command, lets you specify parameters for
finding an address.  After you enter the geocoding directory and
parameters on this dialog box and then click **OK**, you continue to the
**[Find
Address](find_address_dialog_box.htm "Find Address Dialog Box"){#h131920
.jumptemplate target="_self"}** dialog box.

### Dialog Box Options {#dialog-box-options .heading3}

**Geocoding directory**

Select the geocoding directory file (XML) that has information for one
or more geocoding data sets, which are by default in the GeoMedia
\\*Warehouses* folder.

**Geocoding dataset**

Select the data set name to geocode against from the drop-down list of
all the data set names in the specified geocoding directory file. If
there is more than one data set, the additional item **\<By address
element\>** is added to the top of the drop-down list.  If **\<By
address element\>** is selected, you must specify the **Address element
name** whose corresponding value is used for determining the geocoding
data set (that is, the specified address element defines the geocoding
data set name to be used to find the address location).

**Address element name**

Select the address element to be used to specify the name of the
geocoding data set to be used (if a geocoding directory contains a
number of named geocoding data sets).  This drop-down list is enabled
only if the **Geocoding dataset** as been set to **\<By address
element\>**.

**Input address format**

Select the input address format supported by the selected Geocoding data
set.  By default, the first input address format is selected.  If **\<By
address element\>** is the selected data set, this list is populated
with all the input address formats listed in the geocoding directory.

**Output**

**Minimum match score**

Enter the value that determines if an address has been successfully
matched.  This number must be in the range 0 to 100.  If a match
operation obtains a match score of at least this value, the match status
is displayed as **Matched**.  If the match score obtained is less than
this value, the match status contains descriptive text detailing the
mismatch.  The default value is 100.

**Offset distance/unit**

Enter the offset value.  The default value is 2 meters.  Offset is not
used for intersection or rooftop geocoding.  The **Units** drop-down
list contains all available linear units.

**Squeeze factor**

Type a value between 0% and 100% to specify the squeeze factor that
moves the geocoded points away from the end points of the street
centerline. This value determines how the house numbers are interpolated
along the street centerline. The default value is 100%.

This value is ignored for intersection addresses and for rooftop
geocoding. This value specifies what part of a street centerline is used
for the geocoded point's placement. If the street centerline's length is
L, then all geocoded addresses are located along the middle part of the
centerline of length \<value\> \* L. If the specified value is 100%,
locations are interpolated along the whole centerline and, thus, can be
close to its endpoints. If the property's value is 0, then all geocoded
points on this centerline are located exactly in the middle of it.

**Maximum number of candidates**

Type the maximum number of match results displayed in the **Match
results** grid on the **Find Address** dialog box by the specified value
in this field. The default value is 100, which returns the 100 highest
match scores. The valid values are positive integers ranging from 1 to
1000.

**Style**

Click this button to open the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** dialog box and to set the optimum map
window display of the geocoded address point geometry results.  The
default style is the default point geometry style.
