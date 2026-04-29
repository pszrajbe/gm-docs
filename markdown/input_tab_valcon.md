#### Validate Connectivity Dialog Box - Input Tab {#t341769 .heading4}

Use this tab to select the feature classes to validate.

### Tab Options {#tab-options .heading3}

**Validate features in**

Allows you to select the following for validation:

- One or more feature classes in an open read-only or read-write
  connection.
- One or more features classes in a set of available queries.
- A select set.

The list includes only features whose geometry type is point, line,
area, and anyspatial.  You can hover the cursor over the selections in
the list to see a tool tip indicating the geometry type of the feature
class.

**With features in**

(Optional)  This list appears only if you select the **Advanced feature
selection** check box (see below).  It is identical to the **Validate
features in** list.

**Load**

Click **Load** to display the [Load Query Names from
File](load_query_names_from_file_dialog_box.htm "Load Query Names from File Dialog Box"){#h341962
.jumptemplate target="_self"} dialog box where you can select an XML
document containing the feature classes and queries to be checked for
anomalies.

**Save As**

Click **Save As** to save the selected feature classes and queries to an
XML document.

**Advanced feature selection**

Check this box if you want to select two groups of feature classes to
validate.  A second group appears on the dialog box under the heading
**With features in**.  This selection is saved as a session preference.
