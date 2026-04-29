#### Query Connectivity Dialog Box {#t131679 .heading4}

Select **Toolbox \> Validate Connectivity \> Query Connectivity** to
open the **Query Connectivity** dialog box. Use this dialog box to
specify the feature class or query for which connectivity will be
validated, the conditions to be found, and the output name and options.

![](o761933.png){#f761933 .hgdalloutputslinkedgeomediatemplate
height="427" width="502" vspace="0" hspace="0" align="bottom"
border="0"}

### Dialog Box Options {#dialog-box-options .heading3}

**Query connectivity between**

Specify the feature classes or queries to be used in the validation.

**Features in**

There are two **Features in** fields. To validate connectivity within a
single feature class or query, the same feature class/query must be
entered in both **Features in** fields. To validate connectivity within
two feature classes or queries, select one in the left field and the
other in the right field.

**Options**

**Find**

Specify the connectivity conditions to be found for the selected feature
classes or queries and the tolerance to be used in locating them. You
can choose from six connectivity conditions, in addition to the
tolerance.

**Undershoots**

Undershoots occur when the end of a linear geometry falls short of
intersecting another geometry as it should. Geometry types affected:
linear (single, discontiguous, or composite geometry).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Undershoot detection examines each
geometry and compares it to all other nearby geometry. If another
geometry is within the tolerance provided and meets the criteria for an
undershoot, it will be flagged.

**Overshoots**

Overshoots occur when the end of a linear geometry extends beyond the
point at which it should intersect with and stop at another geometry.
Geometry types affected: linear (single, discontiguous, or composite
geometry).

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Overshoot detection examines each
geometry and compares it to all other nearby geometry. If another
geometry is within the tolerance and meets the criteria for an overshoot
it will be flagged.

**Node mismatches**

Node mismatches are created when a point geometry or the end of a linear
geometry falls short of intersection with a vertex of another geometry.
Geometry types affected: point (discontiguous) and linear (single,
discontiguous, or composite geometry).

**Unbroken intersecting geometry**

Unbroken intersecting geometry occurs when features cross over or
overlap one another instead of intersecting only at their end points.
Only linear features can be broken. Geometry types affected: linear
(single, discontiguous, or composite geometry).

**Non-coincident intersecting geometry**

Non-coincident intersecting geometry occurs when features cross over or
overlap one another without creating corresponding vertices at the
intersection. Geometry types affected: linear (single, discontiguous, or
composite geometry), and area (single, discontiguous, or composite
geometry).

**Nearly coincident geometry**

Nearly coincident geometry occurs when an interior vertex of one
geometry falls short of either a vertex of another geometry or an edge
of another geometry. Geometry types affected: point (discontiguous),
linear (single and discontiguous geometry), and area (single and
discontiguous geometry, boundary and holes).

**Tolerance**

Set to determine the tolerance value and units to be used in locating
connectivity problems. The tolerance value is a distance threshold at
which two feature geometries are considered to be either attached or
separated. The tolerance value must be a positive number.

**Output results as query**

Allows you to store the results of the validation by creating a new
query.

**Query name**

Accept the default query name, or enter a new name.

**Description**

Enter a description for a new query, or edit an existing description.
(Optional)

**Display results in map window**

Select to display the results of the validation in a map window.

**Map window name**

Accept the existing map window, or enter a new map window name.

**Style**

Select to open the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** dialog box and to specify a new display
style for the validation results.

**Display results in data window**

Select to display the textual results of the validation in a data
window.

**Data Window name**

Accept the existing data window, or enter a new data window name.
