##### Filter Dialog {#t115176 .heading5}

Generate a subqueue based on an attribute query filter. This dialog
opens when you click **Define** on the **Create Subqueue** dialog.

### Dialog Options {#dialog-options .heading3}

**Attributes**

For the selected queue, displays all attributes on which you can query.
Click an attribute to select it, and click the down arrow to place it in
the expression box at the bottom of the **Filter** dialog. This dialog
supports aliases for attribute names. Aliases are user-friendly names
defined by you that do not follow the standard GeoMedia naming
conventions and can contain special characters and spaces. You can
define such aliases using the **Rename Attribute** dialog within
**Categories** command, **Attribute Selection** command, and elsewhere.
If an alias is present for an attribute, the alias name is presented
rather than the original attribute name. When the selected attribute has
an alias and is placed in the expression box, it is enclosed within a
unique special character combination (alias delimiters). This is
required to distinguish aliases from the original attribute names, so
that they can be replaced with the original attribute names for
filtering. You can also enter an expression that uses alias names
instead of original names, but the alias names must be enclosed within
the alias delimiters. For example, if the original attribute name is
"STATE_NAME" and the alias name is "State Name", the expression
"STATE_NAME = 'Alabama'" must be entered as "{#State Name#} =
'Alabama'".

**Operators**

Select the operators that you can use to define a query filter. You can
click one of the buttons or select an operator from the list. The button
operators are the same for all
[warehouses](javascript:toggleInline('130799') "warehouse"){#h130799
.expandinginlinetemplate target="_self"}[ Source of geographic data for
the software.]{#d130799 .expandinginline style="display:none"}. The
operators that you access from the list vary depending on the type of
warehouse
[connection](javascript:toggleInline('130801') "connection"){#h130801
.expandinginlinetemplate target="_self"}[ The link between a
GeoWorkspace and a warehouse.]{#d130801 .expandinginline
style="display:none"}. A default set of operators is provided for SQL
Server and Oracle Object Model connections. If a specific operator is
not in the list, you may be able to enter it manually.

**Show Values**

Show a sorted, unique list of values, including the list
domain/codelist, if available, for the selected attribute. You can
select a value from the list or enter a value in the text box. When you
select to display all possible values, it may take some time for the
values to be returned. After selecting a value from the list, click the
down arrow to place it in the expression box.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} **Show Values** has a limit of
32,000 unique values. To view all of the attribute values, select
**Window \>** **New Data Window**. To view the attribute values in a
**Queued Edit Data Window**, click **Additional commands** on the
**Queued Edit** option and select **Display Queued Edit Data Window**.

**Clear**

Erase the query information you have specified without closing the
dialog so that you can enter new query information.
