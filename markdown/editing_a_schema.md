##### Editing a Schema {#t341726 .heading5}

Use this procedure to add, edit, or remove feature class definitions of
the selected schema.

### Before You Begin {#before-you-begin .heading3}

This procedure assumes that you have already completed the following
steps:

1.  Within GeoMedia Professional, select **Manage Data \> Schemas \>
    Schema Manager**.

    *The* **Schema Manager** *dialog box displays*.

2.  There is at least one defined schema.

### Procedure {#procedure .heading3}

1.  On the **Schema Manager** dialog box, select the schema you want to
    edit and click **Edit**.

    If the selected schema is blank, the **Add/Edit Feature Class
    Definitions** dialog box displays as shown below.  You must add all
    feature class, attribute, and geometry information.

    ![](o342228.png){#f342228 .hgdalloutputslinkedgeomediatemplate
    height="490" width="528" vspace="0" hspace="0" align="bottom"
    border="0"}

    If the selected schema was created using the GeoMedia warehouse
    connection or you selected an existing populated schema, the dialog
    box displays as shown below, with the feature class, attribute, and
    geometry information already populated.  You can add feature
    classes, or remove or edit existing feature classes.

    ![](o342229.png){#f342229 .hgdalloutputslinkedgeomediatemplate
    height="490" width="528" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Follow these steps to add a new feature class.
    1.  Click **New**.

        ![](o342230.png){#f342230 .hgdalloutputslinkedgeomediatemplate
        height="490" width="528" vspace="0" hspace="0" align="bottom"
        border="0"}

    2.  Type the name of the new feature class in the **Feature class
        name** field of the **General** tab.

    3.  Optionally, type a **Description**.

    4.  Select a **Geometry Type**.

3.  Follow these steps to add attributes.
    1.  Click the **Attributes** tab.

        ![](o342231.png){#f342231 .hgdalloutputslinkedgeomediatemplate
        height="490" width="528" vspace="0" hspace="0" align="bottom"
        border="0"}

    2.  Type the **Name** of the first attribute.

    3.  Tab to or click in the **Type** field.

        **Text** *is displayed by default for the Attributes tab and its
        related information like* **Length***,* **Hypertext***, and*
        **Default Value** *can be defined at the bottom of the dialog
        box.  By default the length of a text field is 50.  You cannot
        have a length of less than 1.*\
        ![](o342232.png){#f342232 .hgdalloutputslinkedgeomediatemplate
        height="490" width="528" vspace="0" hspace="0" align="bottom"
        border="0"}

        ![light_bulb_icon](light_bulb_icon.png){#f769381
        .sgialloutputslinkedimaginetemplate height="40" width="40"
        vspace="0" hspace="0" align="bottom" border="0"} By default, the
        attribute type **Text** is displayed. You may change the type as
        desired.

        If you select any of the number attribute types (Byte, Integer,
        Long, Single, Double, Currency), the **Format**, **Default
        Value**, and **Decimal** places fields display as shown above.

        If you select **Text** as the attribute **Type**, the field
        names are **Length**, **Default value**, and **Hypertext**.

        If you select the data type of Date, the Format field will
        contain a drop-down list with the values Date, Time, Date/Time.

        If you select the data type of **Boolean**, instead of
        **Format** the field name is changed to **Wording** and the
        drop-down list contains the values True/False, Yes/No, and
        On/Off.  A **Custom** button will display next to the
        **Wording** field in order for you to provide custom wording for
        a Boolean type.  Clicking this button displays a [Custom
        Boolean](sm_custom_boolean_dialog_box.htm "Custom Boolean Dialog Box"){#h342239
        .jumptemplate target="_self"} dialog box that allows you to
        define customized affirmative and negative values.

        ![](o342233.png){#f342233 .hgdalloutputslinkedgeomediatemplate
        height="161" width="319" vspace="0" hspace="0" align="bottom"
        border="0"}

    4.  If you want to add a picklist to an attribute or view the
        existing picklists for that attribute, click the **Set
        Picklist** button to display the **[Set
        Picklist](sm_set_picklist_dialog_box.htm "Set PickList Dialog Box"){#h342240
        .jumptemplate target="_self"}** dialog box.

        ![](o342234.png){#f342234 .hgdalloutputslinkedgeomediatemplate
        height="457" width="482" vspace="0" hspace="0" align="bottom"
        border="0"}

    5.  Optionally, type a **Description** for the attribute.

    6.  By default, the attribute is **Displayable**.  Click the box in
        this field if you want to turn off the display.

    7.  If you want to add the attribute to the global list, click in
        the **Add to Global** field and then click
        ![](o342235.png){#f342235 .hgdalloutputslinkedgeomediatemplate
        height="16" width="19" vspace="0" hspace="0" align="bottom"
        border="0"} to display the **[Add to
        Globals](sm_add_to_globals_dialog_box.htm "Add to Globals Dialog Box"){#h342241
        .jumptemplate target="_self"}** dialog box.

        ![](o342236.png){#f342236 .hgdalloutputslinkedgeomediatemplate
        height="262" width="322" vspace="0" hspace="0" align="bottom"
        border="0"}

    8.  Continue to add attributes as needed.

4.  Follow these steps to add geometry information.
    1.  Click the **Geometry** tab.

        ![](o342237.png){#f342237 .hgdalloutputslinkedgeomediatemplate
        height="490" width="528" vspace="0" hspace="0" align="bottom"
        border="0"}

    2.  In the **Name** field, type the graphic attribute name (for
        example, **Geometry** for an attribute that has a geometry type
        of Line, Area, or Point, or **Offset** for an attribute that has
        a geometry type of Text).

    3.  Tab or click in the **Geometry Type** field and use the
        drop-down arrow to select the type.

        ![light_bulb_icon](light_bulb_icon.png){#f769381_1
        .sgialloutputslinkedimaginetemplate height="40" width="40"
        vspace="0" hspace="0" align="bottom" border="0"} By default the
        Geometry type **Point** is displayed.  You may change the type
        as desired.

    4.  Optionally, type a **Description**.

    5.  If you want to add the geometry to the global list, click in the
        **Add to Globals** field and then click
        ![](o342235.png){#f342235_1 .hgdalloutputslinkedgeomediatemplate
        height="16" width="19" vspace="0" hspace="0" align="bottom"
        border="0"} to display the **Add to Globals** dialog box.

5.  Follow these steps to edit feature classes, attributes, or
    geometries.
    1.  Select the feature class entry you want to edit.

        *The feature class name you selected displays in the* **Feature
        Class Name** *field on the* **General** *tab.  You can modify
        the name if desired.*

    2.  If you want to edit existing attributes, click the
        **Attributes** tab.

    3.  Select the attribute and make any desired changes.

    4.  If you want to edit existing geometries, click the **Geometry**
        tab.

    5.  Select the geometry entry and make any desired changes.

6.  Follow these steps to remove feature classes, attributes, or
    geometries.
    1.  Select the feature class, attribute, or geometry entry that you
        want to remove, and click **Remove**.

        *A message box displays asking if you are sure you want to
        remove the selected entry*.

    2.  Click **Yes**.

7.  Once you have completed all your feature class additions, edits, or
    removals, click **OK**.

    *The* **Add/Edit Feature Class Definitions** *dialog box dismisses
    and the Schema Manager dialog box re-displays*.

8.  Click **Save** on the **Schema Manager** dialog box to save all of
    your schema changes.

    *If you click* **Close**, *a message box displays asking if you want
    to save the schema changes if you did not previously save them*.
