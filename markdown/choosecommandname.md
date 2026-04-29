### Command Information {#t158728 .heading3}

A command must be an automation server. An automation server requires a
class module. Provide the name, description, and tooltip of this class
module.

A command is created as a Visual C# or Visual Basic .NET project.
Specify the name and location for the project which will contain the
command.

## Dialog Box Options {#dialog-box-options .heading2}

**Command Name**

If you chose **Create a new project for command** in **Introduction**,
enter the command name in the text box. The command name is the value of
the Name property of the class. It is also used as the name of the file
in which the class is stored.

If you chose **Edit command set information** in **Introduction,**
select the command name that you wish to edit from the drop-down list
box.

If you chose **Delete command from command set** in **Introduction**,
select the command name that you wish to delete from the drop-down list
box. Press the **Finish** button to immediately delete the selected
command from the command set.

**Command Description (status message)**

If you chose **Create a new project for command** in **Introduction**,
enter a description in this text box, which is displayed in the
application status bar when the mouse cursor hesitates over the command
in the GeoMedia-based application.

If you chose **Edit command set information** in **Introduction**,
modify, if necessary, the description which is displayed in the
application status bar when the mouse cursor hesitates over the command
in the GeoMedia-based application.

**Command Tooltip**

If you chose **Create a new project for command** in **Introduction**,
enter text for a tooltip. This tooltip is used as the name of the
command in the **Customize** dialog box.

If you chose **Edit command set information** in **Introduction**,
modify, if necessary, the tooltip. This tooltip is used as the name of
the command in the **Customize** dialog box.

Classes do not have an explicit tooltip property. In order to provide
this functionality, the tooltip is appended to the class description
with a delimiter.

**Project Name**

A command is contained inside a project.

Enter a project name. The combination of the project name and command
name must be unique.

**Select Folder**

Select the file location for your project from the folder list with the
Browse button. In the browse window you can create new subfolders if
necessary.
