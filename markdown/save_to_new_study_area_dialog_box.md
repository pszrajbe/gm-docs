##### Save to New Study Area Dialog Box {#t367344 .heading5}

This command saves one or more layers in the process chain to a new
Study Area.

### Details {#details .heading3}

**Study Area Information**

**Connection**

Select a connection where the new Study Area will be created.  The
default value is the active connection.

**Name**

Type a name for the new Study Area.  The default name is **Elevation
Workbench**.  If a Study Area already exists by the name you specify, an
index number will be appended to the name to make it unique.  For
example, Elevation Workbench_1, Elevation Workbench_2, and so on.

**Layers to save**

Select one or more layers to save.

**Select All/Unselect All**

Click these buttons as a fast way to select or unselect all of the
layers in one click.

**Save**

Saves the selected layers to a new Study Area, creating a Grid Analysis
layer for each selected layer.  The **Precision** value entered on the
**Elevation Workbench** dialog box is applied to every layer that is
saved.  The new Study Area can be seen in the Study Area List by
selecting the **List** command.

- If the selected connection points to an SQL Server database, you have
  the option of specifying an output path for the new Study Area.  If
  you do not specify an output path, the new Study Area is created in
  the system temporary folder.
- If the selected connection points to an Access database, see [Study
  Area](StudyArea.htm "Study Area"){#h367428 .jumptemplate
  target="_self"} for information on how the selected Grid Analysis
  layers are saved.
