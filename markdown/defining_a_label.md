##### Defining a Label {#t131718 .heading5}

Use **Insert Label** to define the content and layout of a label in the
[map window](javascript:toggleInline('130837') "map window"){#h130837
.expandinginlinetemplate target="_self"}[ The window in which you view
feature geometries, images and labels, as well as the North arrow, scale
bar, and legend.]{#d130837 .expandinginline style="display:none"} .
[Labels](javascript:toggleInline('130865') "labels"){#h130865
.expandinginlinetemplate target="_self"}[ Text strings for display in a
map window that you insert as features in a feature class of a
warehouse, or output as a query in a GeoWorkspace.]{#d130865
.expandinginline style="display:none"} are text strings that you insert
as features in a [feature
class](javascript:toggleInline('130930') "feature class"){#h130930
.expandinginlinetemplate target="_self"}[ The classification to which
each instance of a feature is assigned. For example, a data set
generally consists of several feature classes, such as roads, bridges,
schools, and churches.]{#d130930 .expandinginline style="display:none"}
of a [warehouse](javascript:toggleInline('130799') "warehouse"){#h130799
.expandinginlinetemplate target="_self"}[ Source of geographic data for
the software.]{#d130799 .expandinginline style="display:none"} , or
output as a [query](javascript:toggleInline('130884') "query"){#h130884
.expandinginlinetemplate target="_self"}[ To request information from a
database; also the request itself. You run queries on feature classes
and on other queries. You can define both attribute filter and spatial
queries. Labels and joins can also be stored as queries.]{#d130884
.expandinginline style="display:none"} in a GeoWorkspace. To create
labels, you must have an active [map
window](javascript:toggleInline('130837_2') "map window"){#h130837_2
.expandinginlinetemplate target="_self"}[ The window in which you view
feature geometries, images and labels, as well as the North arrow, scale
bar, and legend.]{#d130837_2 .expandinginline style="display:none"} and
an open warehouse
[connection](javascript:toggleInline('130801') "connection"){#h130801
.expandinginlinetemplate target="_self"}[ The link between a
GeoWorkspace and a warehouse.]{#d130801 .expandinginline
style="display:none"} (this connection must be read-write if you want to
output labels as a feature class, whereas for query output, it can be
either read-write or read-only). The content of the label may be
composed of keyed-in text and one or more attribute values derived from
values stored in the warehouse.

Outputting as a query allows the labels to be automatically associated
with the feature being labeled. Thus, labels automatically update if
attribute values on which they are based change and are moved, deleted,
and so forth, when their corresponding features are edited. However,
labels cannot be edited until they are output to a read-write feature
class. Conversely, outputting as a feature class does not provide the
active link for attribute values, but allows the labels to be edited
independently of their corresponding features.

1.  Select **Vector \> Text and Labels \> Insert Text and Labels \>
    Insert Label** (GeoMedia Professional) and **Vector \> Annotation \>
    Insert Label** (GeoMedia Advantage and GeoMedia Essentials) to open
    the **[Insert
    Label](label_dialog_box.htm "Insert Label Dialog Box"){#h131715
    .jumptemplate target="_self"}** dialog box.
2.  From the **Label features in** drop-down list, select the feature
    class or query to be labeled.
3.  Click attributes in the **Attributes** list box to place them in the
    **Layout** text box.
4.  In the **Layout** text box, type any additional text to appear in
    the label. Press CTRL+ENTER to create a new line.
5.  To define each label\'s orientation, select the appropriate
    **Orientation** option (**Orient to geometry** or **Place at
    angle**).  If you select **Place at angle**, enter the appropriate
    rotation angle in the **Deg** field.
6.  Select the appropriate label alignment from the **Alignment**
    drop-down list.
7.  *Optional:*  To define the distance each label is placed from its
    origin, specify the horizontal and vertical offsets.
8.  *Optional:*  To specify that contiguous linear features with
    duplicate labels should not be placed, check the **Place single
    label along contiguous linear features** check box.
9.  To output as a query, select the **Query** option button. Accept or
    override the default query name assigned in the **Query name** text
    box, and assign an optional description using the **Description**
    text box.
10. *Optional:*  To enable the future placement of leader lines, select
    the **Enable leader lines** check box; then select the read-write
    connection from the **Connection** drop-down list to which the
    leader line feature class will be output.  Select the leader line
    feature class name or type in a new feature class name; then enter
    an optional description.
11. *Optional:*  To output to a feature class, select the **Feature
    Class** option button. From the **Connection** drop-down list,
    select the read-write connection to which the feature class will be
    output, type or select the feature-class name from the **Feature
    class** drop-down list, and assign an optional description using the
    **Description** text box.
12. Specify the map window in which to display the new labels by typing
    or selecting a map window name from the **Map window name** text
    box.
13. *Optional:*  Click **Style** to change the default text style using
    the **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
    .jumptemplate target="_self"}** dialog box.
14. Click **OK**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- If you want to print your map and labels using the font size defined
  in the text style, you must set the nominal map scale equal to the
  print scale. See [Defining a Coordinate System for a
  GeoWorkspace](defining_a_coordinate_sy00000042.htm "Defining a Coordinate System for a GeoWorkspace"){#h130824
  .jumptemplate target="_self"} and [Setting the Paper Size and
  Scale](setting_the_paper_size_and_scale.htm "Setting the Paper Size and Scale"){#h131719
  .jumptemplate target="_self"} for more information.
- To simplify the task of remembering which warehouse contains labels
  for a particular connection, you can create a warehouse dedicated to
  labels only.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Basic Text and Labels](479273.htm){target="_self"}                   |
|                                                                       |
| [Inserting Labels Interactively in GeoMedia                           |
| Professional](inserting_labels_interactively.htm){target="_self"}     |
|                                                                       |
| [Inserting Text](inserting_text.htm){target="_self"}                  |
|                                                                       |
| [Selecting and Searching for                                          |
| Text](selecting_and_searching_for_text.htm){target="_self"}           |
|                                                                       |
| [Redigitizing Text in GeoMedia                                        |
| Professional](redigitizing_text.htm){target="_self"}                  |
|                                                                       |
| [Editing Text](editing_text.htm){target="_self"}                      |
|                                                                       |
| [Inserting Leader Lines](inserting_leader_lines.htm){target="_self"}  |
|                                                                       |
| [Resolving Text                                                       |
| Conflicts](resolving_text_conflicts.htm){target="_self"}              |
+-----------------------------------------------------------------------+
