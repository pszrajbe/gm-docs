## Insert Reference Index Dialog Box {#t132915 .heading2}

**(Layout Window Only)**

After placing a reference grid on the map in the layout window, you can
use the **Layout \> Composition \> Grids and Index \>** **[Insert
Reference
Index](inserting_a_reference_index.htm "Inserting a Reference Index"){#h132672
.jumptemplate target="_self"}** command and this dialog box to generate
a corresponding reference index.

### Dialog Box Options {#dialog-box-options .heading3}

**Features to index**

Select the point and graphic text features to index from the drop-down
list.  For text features, the indexing is based on the graphic text
string. In this scenario the contents of the index correspond with the
labels in the map. For point features, the indexing is based on an
attribute of the point feature. In this scenario, the contents of the
index correspond with text attributes of the point data. For example, if
the map contained school symbols, the index could contain the school
names or some other attribute associated with the school feature class
or query.

**Attribute**

If a point feature has been selected for indexing, select an attribute
to be used in the index.  This text box in enabled only for point
features.

**Text**

**Title**

Select to define that a title will be placed at the top center of the
index.

**Alphabetic sub-heading**

Select to specify that additional subheading text (a single uppercase
\"A\", an uppercase \"B\", and so forth) will be inserted at the
appropriate places in the index to denote the beginning of another
letter sequence.  The subheadings for numbers come first, followed by
characters sorted alphabetically.  Only the numbers and characters used
by the index entries will be added.  For example, if there are no
entries in the index beginning with \"x\", an \"X\" subheading will not
be added.  Note that these additional subheadings add to the quantity in
the **Number of items** text box and can therefore affect the column and
row calculation.

**Font**

Click these buttons as appropriate to open the
**[Font](font_dialog_box.htm "Font Dialog Box"){#h131083 .jumptemplate
target="_self"}** dialog box and to specify the font characteristics for
the title and subheadings. The following defaults are used when the
command is first started:

Title:  Arial, Bold, 10 pt., no strikeout or underline, Black, Western
script.

Sub-heading:  Arial, Bold, 8 pt., no strikeout or underline, Black,
Western script.

**Feature text:  Font**

Click this button to open the **Font** dialog box and to specify the
font style for the remaining text in the index.

When the command is first started, the following defaults are used:
 Arial, Regular, 8 pt., no strikeout or underline, Black, Western
script.

**Prefix options**

Select these options to adjust prefixes.

**Ignore prefix when sorting**

Select to adjust the sort order of the feature text by ignoring the
defined prefixes during the sort.  For example, if the defined prefix
were \"Rue de\", the **Rue de Orleans** entry would be placed as **Rue
de Orleans** with the **O**s rather than the **R**s. The text box
contains a list of strings separated by commas (,) that are used to
define which prefixes to ignore.

**Remove prefix from index**

Select to remove the defined prefixes from the index.  For example,
**Rue de Orleans** would be listed without the prefix \"Rue de\" and
would be displayed as just **Orleans**.

**Index format**

**Number of items**

This is a read-only field showing the number of items in the index,
which is calculated once the feature to index is selected.  This number
is used to determine the number of rows or columns.  Note that your
selection of other options on this dialog box can affect the number of
items in the index, for example, if you add subheadings or choose to
ignore or remove prefixes when sorting.

**Columns**

The default column number is the number of items in the index divided by
the number of rows.  If you type a new number of columns, the number of
columns is updated appropriately.  If another value is changed that
affects the calculation, the number of columns takes precedence.

**Rows**

The default row number is the number of items in the index divided by
the number of columns.  If you type a new number of rows, the number of
columns is updated appropriately.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}  Rounding of large numbers can
affect the number of rows and columns and how they are calculated.

**Column width**

Type the column width.  (You will be warned if the column width you
enter is too small and may cause word wrap that results in the index
being misaligned.)

**Column spacing**

Type the column spacing.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}  The inter-column order is
feature/grid.  The alignment of the two parts of the column is left
justified.

**Index placement options**

**Place by point**

Select to place an index by one point (using font and spacing
information).

**Place by rectangle**

Select to place an index by two points (overriding font and spacing to
fit the two points, forming a rectangle).

**Output to file**

Select to output the index to a text file.  Choosing this option may
override some parameters.
