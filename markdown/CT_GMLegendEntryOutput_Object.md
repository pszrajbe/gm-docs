# GMLegendEntryOutput Object

### Description

The **GMLegendEntryOutput** object allows a recordset to be output to a
new or existing Map Window legend through a single reusable control.

Properties for **GMLegendEntryOutput** object provide the following
controls:

- Specify the input recordset to be output to legend entry in a Map
  Window.
- Specify the specific geometry field within the input recordset.
- Specify the application associated with the object.

This control also has an Execute method, which actually performs the
output operation. Specific characteristics of this control are listed
below:

- The Map Window combobox allows a Map Window name to be keyed in or one
  to be selected from the list. All Map Window(s) in current **Windows**
  collection are listed. The default selection is the active Map Window.
  Otherwise, the default is the first Map Window in the list, or if no
  Map Windows exist, the default is "MapWindow\<identifier\>" where
  \<identifier\> is a unique integer identifier.
- If an existing window is selected or keyed in, it is made active, and
  its legend is automatically displayed (autofit setting of existing
  legend is honored). The new legend entry is added to the top of the
  window's legend, is displayed, and is set to locatable. If the new
  legend entry is the only one in the Map Window, its features are
  automatically fit; whereas if at least one legend entry already
  exists, no fit operation is performed.
- If a new Map Window is keyed in, the name cannot be an empty string,
  but can contain spaces. The new Map Window is created and made active,
  and the name keyed in is assigned to the title of the new Map Window
  (**MapWindow.Caption**). Its legend is displayed and fit, and is set
  to locatable.
- For queries, the style is assigned to the legend entry as follows:
  1.  If a style file exists whose file name exactly matches the query
      name, the style definition will be loaded from the style file. The
      folder that is searched for style files is specified on the File
      Locations tab of the Options dialog; any existing subfolders based
      on geometry type are also searched.
  2.  If no style file exists, a default style will be assigned for the
      field type specified by this control's InputGeometryFieldName
      property. If this field is not specified, the primary geometry
      field is used. If the metadata extension is not available, the
      first spatial field encountered in the recordset is used. If no
      spatial field is present, the first graphic field is used.
      Otherwise, an error is thrown.
- For feature classes, the style is assigned to the legend entry as
  follows:
  1.  If a Master Legend entry exists for the feature class, it will be
      used.
  2.  If no Master Legend entry exists, the Style Files folder and
      subfolders are searched. If a style file exists whose name exactly
      matches the feature class name, it will be loaded.
  3.  If neither a Master Legend entry nor a style file exist, a default
      style will be assigned based on the primary geometry type of the
      feature class.
- Legend entry title is set to the Name property of the **Query** object
  associated with the control's input recordset. If no **Query** object
  is available, Name property off the **GRecordset** is used.
- The **Style** button allows selection of the style in which to display
  the input recordset before sending to a new or existing Map Window.
  This is a standard **GMStyle** control that invokes the **Style**
  **Definition** dialog. The tab enabled on the **Style** **Definition**
  dialog box is determined based on *gdbSubtype* of the field specified
  by this control's **InputGeometryFieldName** property. Once a style is
  defined manually using the **Style** button, no further style files
  will be loaded, regardless of subsequent changes to the name of the
  input recordset. A style manually defined by a user takes precedence
  over style files.

### Remarks

The following list describes specific validation characteristics and
rules of this control:

- When **Application** property is set to GeoMedia, the Map Window
  combobox is populated but remains disabled.
- When **Application** property is set to NULL, the Map Window combobox
  is cleared and disabled.
- Both the **Application** and **InputRecordset** properties must be set
  for the Map Window combobox and the **Style** button to be enabled. If
  one or neither of the properties is set, both are disabled.
- The **InputRecordset** must be set prior to the
  **InputGeometryFieldName**. Setting the **InputRecordset** clears the
  **InputGeometryFieldName** property.
- If the **InputGeometryFieldName** property is set before
  **InputRecordset**, the setting for the **InputGeometryFieldName** is
  ignored.
- The **Execute** method requires both the **Application** and
  **InputRecordset** properties to be set.
