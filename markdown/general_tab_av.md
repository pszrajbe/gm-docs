#### General Tab {#t341754 .heading4}

This tab is displayed when you select **Toolbox \> Geometric Validation
\> Automated Validation**.  Use it to define the geometric and
connectivity rules.

### Tab Options {#tab-options .heading3}

**Rules to apply**

This grid displays a summary of each validation process that is to be
executed.  You can check only one entry at a time. To highlight all the
rows in the grid, press CTRL+A.

**Row number** - Displays the number of the row along with a checkbox
indicating whether the rule is selected for execution.

**Name** - Description of the rule.  To edit the description, double
click in the cell and overtype the value.

**Type** - Indicates whether the rule is a geometric rule or a
connectivity rule.

**Status** - Indicates the status of execution for the rule (pending,
executing, successful, and failed).

**Anomalies** - Displays the number of anomalies that were generated in
the queue for the run of the selected rule.  This corresponds to the
number of items in the queue.

**Load Rule Set**

Click to open an existing validation rule set file through the **Load
Rule Set** dialog.

**Look in**: Select the folder in which to find the rule set.  The first
time you open this dialog, the default folder is *Warehouses* (or other
folder defined as the default for GeoMedia).  The folder you select is
saved as a user preference.

**File Name**: Type or select the name of the file to open.

**Files of type**: The file formats that can be opened.  These include:

- Validation Rule Set Files (\*.csv)
- All Files (\*.\*)

**Save Rule Set**

Click to save the current validation rule set file through the **Save
Rule Set** dialog.

**Save in:** Select the folder in which to save the rule set.  The first
time you open this dialog box, the default folder is Warehouses (or
other folder defined as the default for GeoMedia).  The folder you
select is saved as a user preference.

**File Name:** Type or select the name of the file to open.

**Save as type:** The file formats that can be saved.  These include:

- Validation Rule Set Files (\*.csv)
- All Files (\*.\*)

**New Connectivity**

Click to open the [New Connectivity Rule dialog
box](new_connectivity_rule_dialog_box.htm "New Connectivity Rule Dialog Box"){#h342298
.jumptemplate target="_self"}, where you can create an Advanced
Validation Connectivity rule.

**New Geometry**

Click to open the [New Geometry Rule dialog
box](new_geometry_rule_dialog_box.htm "New Geometry Rule Dialog Box"){#h342299
.jumptemplate target="_self"}, where you can create an Advanced
Validation Geometry rule.

**Properties**

Click to display either the **Connectivity Rule Propertie**s or
**Geometry Rule Properties** dialog box, depending on the rule selected.

**Remove**

Click to remove the selected rule from the **Rules to apply** grid.  The
row is removed from the grid, but is not deleted from the file until you
click **Save Rule Set**.

**Select All**

Click to select all the entries in the **Rules to apply** grid for
execution.  When you click this button, all entries in the **Rules to
apply** grid are checked.

**Unselect All**

Click to unselect all the entries in **Rules to apply** grid for
execution.  When you click this button, all entries in the **Rules to
apply** grid are unchecked.
