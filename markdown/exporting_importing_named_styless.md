#### Exporting and Importing Named Styles {#t531449 .heading4}

You can export named styles to an ERDAS APOLLO *.xml* style definition
and a GeoMedia Smart Client *.xml* style definition; and you can import
named styles from an ERDAS APOLLO .xml style definition, a GeoMedia
Smart Client .xml style definition, and an OGC SLD/SE .xml style
definition using the following commands:

- **Export to \>**
  - **ERDAS APOLLO Style Definition**
  - **GeoMedia Smart Client Style Definition**
- **Import from \>**
  - **ERDAS APOLLO Style Definition**
  - **GeoMedia Smart Client Style Definition**
  - **OGC SLD/SE Style Definition**

You access these commands from the
**[Styles](styles_dialog_box.htm "Styles Dialog Box"){#h534095
.jumptemplate target="_self"}** dialog box pop-up menu displayed when
you right click on a named style or on a style folder. These commands
allow you to have multiple export folders/subfolders/styles and import a
single file/multiple files. During the export or import process, a log
file is created that contains the status of the export or import
command.

There are various limitations when importing or exporting style
definitions. See the next topic, [Style
Limitations](540938.htm "Style Limitations"){#h542248 .jumptemplate
target="_self"}, for information on these limitations.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The initial default folder
location for the **Save As** and **Browse For Folder** dialog boxes used
in these commands is the \<Style Files\> location set on the
![Application button](o441016.png){#f441016
.hgdalloutputslinkedgeomediatemplate height="24" width="45" vspace="0"
hspace="0" align="bottom" border="0"} \> **Options \> File Locations**
tab.

To Export a Named Style to ERDAS APOLLO Style Definition:

1.  Select **Home \> Legend \> Styles**.

2.  Select a named style folder under **Folders** or style(s) in the
    style list of the current folder on the
    **[Styles](styles_dialog_box.htm "Styles Dialog Box"){#h131039
    .jumptemplate target="_self"}** dialog box, and right click to
    display the pop-up menu.

3.  Select **Export to \> ERDAS APOLLO Style Definition**.

4.  If you select one named style, the **Save Style Definition As**
    dialog box is displayed with a file filter of **ERDAS APOLLO Style
    Definition Files (\*.xml)** along with the **All Files (\*.\*)**
    filter; type the file name, and then click **Save** to save the
    named style as an ERDAS APOLLO style definition XML file.

    An **Export Complete** message is displayed.

    OR

    If you select more than one named style or a style folder, the
    **Browse For Folder** dialog box is displayed; select the
    folder/subfolders, and then click **OK** to save the named styles as
    ERDAS APOLLO style definition XML files.

    An **Export Complete** message is displayed.

``` preformatted-small
```

To Export a Named Style to GeoMedia Smart Client Style Definition:

1.  Select **Home \> Legend \> Styles**.

2.  Select a named style folder under **Folders** or style(s) in the
    style list of the current folder on the
    **[Styles](styles_dialog_box.htm "Styles Dialog Box"){#h131039_2
    .jumptemplate target="_self"}** dialog box, and right click to
    display the pop-up menu.

3.  Select **Export to \> GeoMedia Smart Client Style Definition**.

4.  If you select one named style, the **Save Style Definition As**
    dialog box is displayed with a file filter of **GeoMedia Smart
    Client Style Definition Files (\*.xml)** along with the **All Files
    (\*.\*)** filter; type the file name, and then click **Save** to
    save the named style as an GeoMedia Smart Client style definition
    XML file.

    An **Export Complete** message is displayed.

    OR

    If you select more than one named style or a style folder, the
    **Browse For Folder** dialog box is displayed; select the
    folder/subfolders, and then click **OK** to save the named styles as
    GeoMedia Smart Client style definition XML files.

    An **Export Complete** message is displayed.

``` preformatted-small
```

To Import a Named Style from ERDAS APOLLO Definition:

1.  Select **Home \> Legend \> Styles**.

2.  Select **Import from \> ERDAS APOLLO Style Definition**.

    The **Import ERDAS APOLLO Style Definition Files** dialog box is
    displayed with a file filter of **ERDAS APOLLO Style Definition
    Files (\*.xml)** and the **All Files (\*.\*)** filter that allows
    selection of one or more files from a single folder.

3.  Select one or more files from a single folder, and then click
    **Open**.

    All .xml files from the selected folder are imported to the selected
    style folder. An **Import Complete** message is displayed.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The default folder
    is the \<Style Files\> location as specified on the ![Application
    button](o441016.png){#f441016_1 .hgdalloutputslinkedgeomediatemplate
    height="24" width="45" vspace="0" hspace="0" align="bottom"
    border="0"} \> **Options \> File Locations** tab. The initial folder
    for the **ERDAS APOLLO Style Definition Files (\*.xml)** dialog box
    is stored as a session preference.

``` preformatted-small
```

To Import a Named Style from GeoMedia Smart Client Style Definition:

1.  Select **Home \> Legend \> Styles**.

2.  Select **Import from \> GeoMedia Smart Client Style Definition**.

3.  The **Import GeoMedia Smart Client Style Definition Files** dialog
    box is displayed with a file filter of **GeoMedia Smart Client Style
    Definition Files (\*.xml)** and the **All Files (\*.\*)** filter
    that allows selection of one or more files from a single folder.

4.  Select one or more files from a single folder, and then click Open.

    All .xml files from the selected folder are imported to the selected
    style folder. An **Import Complete** message is displayed.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The default folder
    is the \<Style Files\> location as specified on the ![Application
    button](o441016.png){#f441016_2 .hgdalloutputslinkedgeomediatemplate
    height="24" width="45" vspace="0" hspace="0" align="bottom"
    border="0"} \> **Options \> File Locations** tab. The initial folder
    for the **GeoMedia Smart Client Style Definition Files (\*.xml)**
    dialog box is stored as a session preference.

``` preformatted-small
```

To Import a Named Style from OGC SLD/SE Style Definition:

1.  Select **Home \> Legend \> Styles**.

2.  Select **Import from \> OGC SLD/SE Style Definition**.

3.  The **Import OGC SLD/SE Style Definition Files** dialog box is
    displayed with a file filter of **OGC SLD/SE Style Definition Files
    (\*.xml)** and the **All Files (\*.\*)** filter that allows
    selection of one or more files from a single folder.

4.  Select one or more files from a single folder, and then click Open.

    All .xml files from the selected folder are imported to the selected
    style folder. An **Import Complete** message is displayed. For each
    SE file, a single style is imported. For each SLD file, multiple
    styles may be imported.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_3
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The default folder
    is the \<Style Files\> location as specified on the ![Application
    button](o441016.png){#f441016_3 .hgdalloutputslinkedgeomediatemplate
    height="24" width="45" vspace="0" hspace="0" align="bottom"
    border="0"} \> **Options \> File Locations** tab. The initial folder
    for the **OGC SLD/SE Style Definition Files (\*.xml)** dialog box is
    stored as a session preference.

``` preformatted-small
```

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Using Styles](131800.htm){target="_self"}                            |
|                                                                       |
| [Creating, Editing, and Managing                                      |
| Styles](creating_editing_and_managing_styles.htm){target="_self"}     |
|                                                                       |
| [Animating Styles](animating_styles.htm){target="_self"}              |
+-----------------------------------------------------------------------+
