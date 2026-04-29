#### File Menu {#t121431 .heading4}

The **File** menu contains the following options:

**New -** Open the **New** dialog with the default path set to the
CADSchemaDefinition templates folder - \<*GeoMedia program
folder\>\\templates\\CADSchemaDefinition*\> where all the template files
are stored. The dialog has a filter of **CAD Schema Template Files
(\*.csd)**.

By default, the product delivers three template files:

- AutoCadTemplate.csd - Select this template when you are using AutoCAD
  data.
- MstnTemplate.csd - Select this template when you are using
  MicroStation V7 data.
- MstnV8Template.csd - Select this template when you are using
  MicroStation V8 data.

After you select a template, a new .csd file opens with the default name
`Untitled.csd`{.monospace}, based on the selected template. Keyboard
shortcut is Ctrl+N. If there is a .csd file currently open, you are
prompted to save that file before the template selection file dialog
opens.

In order to help you with the normal workflow for defining your *.csd*
file, the Define CAD Server Schema File utility enters a wizard mode
that opens the dialogs that you must use to define the new *.csd* file.

Once you have selected a template and click **New**, the **Select Maps**
dialog opens to select the map files you want to process.

Once you have selected your maps and click **OK**, the **Select
Coordinate System Files** dialog opens to select the coordinate system
files you want to use. 

Once you have selected the coordinate system files and click **OK**, the
**Define Feature Class** dialog opens to define the feature classes for
your .csd file.

Clicking **Cancel** on the **Select Maps** dialog or the **Select
Coordinate System Files** dialog exits this wizard mode to use the menus
to select commands manually.

**Open -** Open the **Open** dialog to select and open an existing .csd
file. Shortcut keys are Ctrl+O. If a *.*csd file is already open, you
are prompted to save that file (if appropriate) before the **Open**
dialog opens. To open a .csd file, select the file and click **Open**.
The title bar changes, displaying the name of the .csd file. The
**Save**, **Save As** and **Close** menu options are activated. The
dialog has a filter of **CAD Schema Definition Files (\*.csd)**. The
selected folders, map files, and coordinate system files are validated
for their existence when a .csd file is opened and appropriate error
messages are given.

**Close -** Close the active .csd file. If any changes were made to the
file, then you are prompted to save the file before closing. If the file
has not been saved to disk, then clicking **Yes** opens the **Save As**
dialog to specify the filename and path to save the file. The options
**Save**, **Save As**, and **Close** are disabled.

**Save -** Save the active .csd file. If the current .csd file has not
been saved before, then this option works just like **Save As**.
Otherwise, it saves the current definition to disk. Enabled only when a
.csd file is open. Shortcut keys are Ctrl+S. For read-only files, the
**Save As** dialog opens to specify a different file name.

**Save As -** Open the **Save As** dialog to enter or select a filename
to be used for the output .csd file. If the file already exists, you are
prompted whether to overwrite the file. Enabled only when a .csd file is
open.

**Exit -** Exit the utility. If any changes were made, a message prompts
you to save the file. When you click **Yes**, then the changes to the
file are saved. When the file has not been saved to disk, then clicking
**Yes** on the message opens **Save As** dialog to specify the filename
and path to save the file.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Menus](menus.htm){target="_self"}                                    |
|                                                                       |
| [Feature Class Menu](featureclassmenu.htm){target="_self"}            |
|                                                                       |
| [Options Menu](optionsmenu.htm){target="_self"}                       |
|                                                                       |
| [Help Menu](helpmenu.htm){target="_self"}                             |
+-----------------------------------------------------------------------+
