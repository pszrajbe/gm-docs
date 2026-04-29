## Find Address Dialog Box {#t131921 .heading2}

The **Find Address** dialog box, accessed through the **Analysis \>
Utilities \> [Find
Address](finding_an_address.htm "Finding an Address"){#h131919
.jumptemplate target="_self"}** command, lets you specify the parameters
used in the geocoding process and lets you start the process and view
the resulting match details.

### Dialog Box Options {#dialog-box-options .heading3}

**Address element**

A read-only column listing the source address elements of the chosen
input address format.  The number and name of the elements in this
column are determined and populated at runtime by your selection of the
Input address format on the **[Find Address
Options](find_address_options_dialog_box.htm "Find Address Options Dialog Box"){#h131917
.jumptemplate target="_self"}** dialog box.  If an address element name
is set as a required element, it is displayed in bold and red font.  If
the \<By address element\> option is chosen for the geocoding data set,
the address element as specified by the Address element name list is
also displayed in bold and red font.

**Value**

Specify the values for each of the corresponding address elements.

**Find**

Click to start the Find Address geocoding operation.  If an address
match is returned, the map window is centered at the current scale on
the point geometry that is the location of the returned address match.
 The match status details are populated in the **Match details** field.

**Clear**

Click to clear the **Match results** grid and the **Address element**
grid, and to place the cursor back into the first row of the **Value**
column of the **Address element** grid.

**Options**

Click to display the **Find Address Options** dialog box, which lets you
specify the geocoding folder and other parameters used in the address
geocoding process.

**Standardized address**

Displays the input address in the standardized format. The standardized
address is displayed even if the geocoding operation results in zero
results.

**Match results**

Displays the following match status details returned from a geocoding
operation:  **Match Score**, **Match Status**, and **Matched Address**.
 In displaying the results, the command locates the point geometry at
the center of your map window that best matches the source address.

**Details**

Click to open the **[Find Address
Details](218967.htm "Find Address Details Dialog Box"){#h218968
.jumptemplate target="_self"}** dialog box, and to display the match
score, match status, and standardized and matched address details of the
selected match candidate in the grid. The standardized address and
matched address are in the same source address format if reverse
transformations are defined in the specified AGI file. This button is
enabled when the **Match results** grid is populated and a single row is
selected.

**Center/Fit**

Click to pan the map window so that the geocoded point of the selected
candidate is displayed at the center. If multiple candidates are
selected, the button label changes from **Center** to **Fit**, and the
points in the points are fit in the map window.
