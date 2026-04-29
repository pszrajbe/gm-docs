## Advanced Search Dialog Box {#t433086 .heading2}

Clicking **Advanced** on the **ERDAS APOLLO Catalog Explorer** dialog
box opens this dialog box to define an advanced text search, including
an optional temporal query.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This dialog box is not resizable.

### Dialog Box Options {#dialog-box-options .heading3}

**Attribute**

Select the appropriate attribute from the drop-down list of available
attributes:

+-----------------------+-----------------------+-----------------------+
| - **WMS Enabled**     | - **Identifier**      | - **Temporal Extent   |
|                       |                       |   End Date\***        |
+-----------------------+-----------------------+-----------------------+
| - **WCS Enabled**     | - **ID**              | - **Acquisition       |
|                       |                       |   Date\***            |
+-----------------------+-----------------------+-----------------------+
| - **Name**            | - **Registration      | - **Creation Date\*** |
|                       |   Date\***            |                       |
+-----------------------+-----------------------+-----------------------+
| - **Title**           | - **Temporal Extent   | - **Modification      |
|                       |   Start Date\***      |   Date\***            |
+-----------------------+-----------------------+-----------------------+
| - **Description**     |                       |                       |
+-----------------------+-----------------------+-----------------------+

An asterisk (\*) indicates those attributes available for a temporal
search.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

No attribute can be added twice to a filter. If you try to add a second
attribute, a message is shown asking you to either overwrite or to
dismiss the present add operation.

If an attribute already exists in a filter and you select the same
attribute again, the **Operator** and **Value** fields populate the
corresponding values already existing in the filter.

**Operator**

Select the appropriate operator from the drop-down list of supported
queryable metadata elements available for framing an advanced query.

**Value**

The **Value** control changes depending on the selected attribute,
either a read-write field or a drop-down list. If the selected attribute
is **Title**, **Name**, **Description**, **Identifier**, or **ID**, the
**Value** field is displayed to key in the value. If the selected
attribute is **WMS Enabled** or **WCS Enabled**, a drop-down list is
displayed with true and false values. If the selected attribute is
**Registration Date**, **Temporal Extent Start Date**, **Creation
Date**, **Acquisition Date**, **Modified Date**, or **Temporal Extent
End Date**, a date picker control is displayed for the value.

**High/Low**

If the selected operator is **Interval**, two calendar controls for the
**Low** and **High** fields are provided for the two values.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The default date for the
**Value**, **High**, and **Low** fields is today\'s date

**Add**

Click to add the defined search to the **Filter** field. You can frame
any number of queries by clicking **Add**. In addition, you can type a
search directly into the **Filter** field.

**Filter**

Contains the defined filter, which you can further edit.

**OK**

Click to close the dialog box and return to the main dialog box.

**Cancel**

Click to close the dialog box and cancel the search.

**Clear**

Click to clear the displayed search from the **Filter** box so that you
can frame a new search.
