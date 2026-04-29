#### Manage Edge Match Rules Dialog Box {#t341854 .heading4}

This dialog box displays when you select **Toolbox \> Edge Match \> Edge
Match Rules**.  Use it to add, modify, and delete edge matching rules.

### Dialog Box Options {#dialog-box-options .heading3}

**Rules connection**

Select a connection from a list of open connections in the GeoWorkspace.
 The first time you select a Rules connection, a message box displays
the message:  \"Tables are missing from the Rules connection.  Do you
want to create them?\"  Click **Yes** to create the tables in the
database.

**Connection 1**

Select a connection from a list of open read/write connections in the
GeoWorkspace.  This is the connection from which feature class names and
attribute names will come when creating rules.  The value is saved as a
user preference.

**Connection 2**

Select a connection from a list of open read/write connections in the
GeoWorkspace.   This is the connection from which feature class names
and attribute names will come when creating rules.  The value is saved
as a user preference.

**Feature class matches**

Displays a list of feature class matches you have selected for edge
matching.

**Connection 1 feature class** - Name of the feature class in Connection
1.

**Connection 2 feature class** - Name of the feature class in Connection
2 that matches the feature class name in Connection 1.

**Add/Modify**

Click to display the **[Add/Modify Edge Match Class
Matches](add_modify_edge_match_class_matches_dialog_box.htm "Add/Modify Edge Match Class Matches Dialog Box"){#h342522
.jumptemplate target="_self"}** [dialog
box](add_modify_edge_match_class_matches_dialog_box.htm "Add/Modify Edge Match Class Matches Dialog Box"){#h342522_2
.jumptemplate target="_self"} where you can add a new feature class
match or make changes to an existing feature class match.

**Remove**

Click to remove the selected row(s) from the **Feature class matches**.
 (The feature class match is not removed from the database until you
click **Save**.)

**Report**

Click to display the information contained in the edge match rules
database.  The report displays in the editor you have defined for text
files.

**Save**

Saves the changes made on the dialog box to the selected Rules
connection.

**Save As**

Displays a **Save As** dialog box that allows you to select a different
GeoMedia connection and save the edge match rules to that connection.

**Close**

Displays a message box that allows you to save the changes made or exit
without saving.
