## Attributes Tab {#t131546 .heading2}

Specifies
[attribute](javascript:toggleInline('130934') "attribute"){#h130934
.expandinginlinetemplate target="_self"}[ A column or field in a
database table; nongraphic information stored in a table and linked to a
feature.]{#d130934 .expandinginline style="display:none"} data for the
feature class.

### Tab Options {#tab-options .heading3}

**Key**

Specifies the primary unique key record of the feature class\'s
attribute. You can set a key by selecting the row for the key attribute
(either by making the [cell](161982.htm#o130891 "cell"){#h130890
.jumptemplate target="_self"} in the **Key**
[column](javascript:toggleInline('131237') "column"){#h131237
.expandinginlinetemplate target="_self"}[ One group of attribute values
for all features displayed in the data window, such as the owners of
parcels of land.]{#d131237 .expandinginline style="display:none"} active
or by selecting the entire row).  Next you click on the **Unset Primary
Key** button or press the Space Bar to toggle the setting.  Multiple key
fields (up to ten) can be defined for a feature class, although only one
attribute of the autonumber data type can be defined, and you can order
the multiple keys appropriately.

**Name**

Specifies the name of the feature class attribute.

**Type**

Specifies the [data
type](javascript:toggleInline('131365') "data type"){#h131365
.expandinginlinetemplate target="_self"}[ The type of value allowed for
a database attribute. For example, one attribute can only contain
alpha-numeric characters, another only contains integer values, and
another only real numbers.]{#d131365 .expandinginline
style="display:none"} of the feature class.

**Description**

Displays a description of the feature class attribute, if one is
defined.

**Length**

Specifies the length of text strings, in bytes. This option is available
only if the data type selected is **Text**.

**Default Value**

Specifies the value to associate with the field when a new
[feature](javascript:toggleInline('130859') "feature"){#h130859
.expandinginlinetemplate target="_self"}[ A geographic entity that is
represented on a map by geometry and defined by nongraphic attributes in
the database. A single instance of a feature within a feature
class.]{#d130859 .expandinginline style="display:none"} is added.

**Hypertext**

Allows you to place a
[hypertext](161982.htm#o131136 "hypertext"){#h131135 .jumptemplate
target="_self"} link. This option is available only if the data type
selected is **Text** or **Memo**.

**Format**

Specifies the format of numbers or dates. This option is available only
if the data type selected is **Byte**, **Integer**, **Long Integer**,
**Single**, **Double**, **Date**, or **Currency**.

**Decimal Places**

Specifies the number of digits after the decimal point. This option is
available only if the data type selected is **Byte**, **Integer**,
**Long Integer**, **Single**, **Double**, or **Currency**. If the data
type is **Byte**, **Integer**, or **Long Integer**, decimal places will
be disabled.

**Wording**

Specifies the text values to display for the two states of Boolean data.
This option is available only if the data type selected is **Boolean**.

**Custom**

Accesses the **[Custom
Boolean](custom_boolean_dialog_box.htm "Custom Boolean Dialog Box"){#h131547
.jumptemplate target="_self"}** dialog box. This option is available
only if the data type selected is **Boolean**.

**Unset Primary Key**

Click to toggle the setting of primary key for the current attribute.
 Ordering of the attributes in defining the primary compound key is
determined by the order in which they are defined.  When a new primary
key is defined, it is appended after the last key is defined.  When a
primary key is undefined, that key is removed and ordering of the
remaining keys is adjusted accordingly.

**Assign/Update Picklist**

Click to assign, update, or clear a picklist definition for the current
attribute.  Clicking this button displays the [Assign Picklist
dialog](1217560.htm "Assign Picklist Dialog Box"){#h1217561
.jumptemplate target="_self"} to allow specifying a Picklist table,
Value attribute, Description attribute, and Filter that define the
picklist for the current attribute.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- **Text** data types in the Length text box that are less than or equal
  to 255 bytes are defined as text types. **Text** data types greater
  than 255 bytes must be defined as **Memo** types.
- The **Decimal Places** option for **Integer**, **Long Integer**, or
  **Byte** data types appears but is disabled.
