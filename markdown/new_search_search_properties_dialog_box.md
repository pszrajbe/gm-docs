## New Search/Search Properties Dialog Box {#t131799 .heading2}

This dialog box, accessed through the **Analysis \> Utilities \>
Searches [\>
Searches](creating_and_modifying_searches.htm "Creating and Modifying Searches"){#h131793
.jumptemplate target="_self"}** command, allows you to either create a
new search or change the properties of an existing search.  The title of
the dialog box changes depending on whether it is accessed from the
**New** button or the **Properties** button on the
**[Searches](searches_dialog_box.htm "Searches Dialog Box"){#h131796
.jumptemplate target="_self"}** dialog box.

### Dialog Box Options {#dialog-box-options .heading3}

**Search for features in**

Select from the drop-down list the input set of features in which to
search.

**Filter** (button)

Click to open the **Filter** dialog box and to select column names and
values for your filter.  Using the **Filter** dialog box, you create a
filter string that contains placeholders for values that will be entered
in the **Search** command (for example, "AVERAGETEMP \> \[Average
temperature\]" or \"CITYNAME like \'\[City name\]\'\").

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When creating a filter string for
text attributes, the search definition uses single or double quotes
(depending on the database type of the warehouse) around the character.
 For example:

Attribute = \'\[prompt\]\'

However, when creating a filter string for numeric attributes, the
numeric attribute should **not** be enclosed in quotes.  For example:

Attribute = \[prompt\]

**Filter**

Displays the current filter of any selected search and allows you to
directly enter or edit the filter string.

**Save search as**

When this dialog box is displayed as the **New Search** dialog box, this
text box shows a unique search name and allows you to edit the name.
 When it is displayed as the **Search Properties** dialog box, this text
box shows and allows editing of the current name of the selected search.
 You must enter a unique name (an error message will be displayed if a
blank or duplicate search name is entered).

**Description**

Displays the description of the selected search and allows you to edit
the description.
