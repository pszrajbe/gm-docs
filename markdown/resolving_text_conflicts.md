##### Resolving Text Conflicts {#t131741 .heading5}

**Resolve Text Conflicts** lets you detect and resolve text overprints
that occur in feature classes or queries.  The command separates text
geometries that do not overlap from text geometries that do overlap.
 The overlap condition is determined by the original location of the
text geometry, the processing scale, and the font parameters.  Any
commands that generate text geometries into feature classes or queries,
such as the **Insert Text** command, are candidates for input.  However,
the primary source of conflict is the **Insert Label**
command. **Resolve Text Conflicts** is especially useful for resolving
the text conflicts that occur when features originate in read-only
warehouses.  You must have an active map window and at least one
read-only warehouse connection to use this command.

You have the option of using the results of the non-conflicting text
output query to display the text feature class, or of using the
conflicting text output query to assist you in identifying the text
geometries that need to be moved or deleted from the input feature
class.

Legend entry definitions for the output text queries are as follows:

- **Non-conflicting** text output query---Uses all of the style
  parameters defined using the **Font** button.  The **Size remains
  constant as display scale changes** check box is unchecked on the
  **Display Properties** dialog box.
- **Conflicting** text output query---Uses all of the style parameters
  defined using the **Font** button, except color, which will be red.
   The **Size remains constant as display scale changes** check box is
  unchecked on the **Display Properties** dialog box.  

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The exception to the previous two
statements occurs if style override has been used.  If it has, the text
will be displayed in the override style in both queries.

Depending on the input to the command, there are two different workflow
options:

- **Input is a query or read-only feature class** - The command
  identifies non-conflicting text and conflicting text.  The input query
  items cannot be moved or deleted, but the text string updates
  dynamically when changes are made to the originating feature\'s label
  attributes in the database.  For example, if the input is a query,
  changing the State_Name attribute from **al** to **AL** in the
  original feature would cause the query to change, which in turn would
  cause the output conflict queries to change.  If the input is a
  read-only feature class, you cannot edit the feature class, so the
  output conflicts query will not change.  You will likely use this
  command to filter the overprints, displaying only the output
  non-conflicting query in the map window instead of the input query or
  read-only feature class.
- **Input is a read-write feature class** - The command identifies
  non-conflicting text and conflicting text.  The input feature class
  items can be moved or deleted, but the text string will not update
  dynamically when changes are made to the originating feature\'s label
  attributes in the database.  For example, in the case where the
  State_Name_Labels text feature class was based on the States feature
  class, and the **Resolve Text Conflicts** command was run on the
  State_Name_Labels feature class, changing the attribute *al* to *AL*
  in States will have no effect on State_Name_Labels and thus no effect
  on the conflicts query.  But a change to the State_Name_Labels feature
  class (using **Edit Text**) would effect the output conflicts query.
   You will likely use this command to identify the overprints (through
  the conflicting text query), to move or delete them from the input
  feature class, and to display the modified input feature class in the
  map window.  Because the input labels are static, you will have to
  rerun the command whenever changes are made to the originating label
  attributes in the database.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The **Resolve Text Conflicts**
command determines conflicts based on the processing scale and font size
settings. To accurately display the result, set the **Nominal map
scale** on the **[Display
Properties](display_properties_dialog_box.htm "Display Properties Dialog Box"){#h131245
.jumptemplate target="_self"}** dialog box equal to the **Processing
scale**, and make sure that the **Style Scaling \> View** option is not
selected on the **Legend** right-click menu dialog box for both output
queries.

To Resolve Text Conflicts

1.  Select **Vector \> Text and Labels \> Resolve Text Conflicts \>
    Resolve Text Conflicts**.

2.  Select the feature class or query from the **Resolve text conflicts
    in** drop-down list on the **Resolve Text Conflicts** dialog box.

3.  Select the appropriate **Scaling method** option.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If you select
    **User-defined**, type a value in the **Processing scale** field to
    change the default value display or to change the **Nominal map
    scale** (from the previous scale setting selection).

4.  Click **Font**; then select the font style parameters.

5.  In the **Resolution criteria** area, select the **Attribute-based**
    option to identify the conflicting text attributes.  Continue with
    Step 6.

    -OR-

    Select the **Automatic** option to identify the conflicts by order
    of placement.  Go to Step 8.

6.  Select the attribute to use to filter the text conflict from the
    **Attribute** drop-down list.

7.  Select the appropriate **Retain text with** option.

8.  *Optional:*  Select the **Output non-conflicting text as query**
    check box to output non-conflicting text as a query.

9.  *Optional:*  Override the default query name, and/or type a
    description.

10. *Optional:*  Select the **Output conflicting text as query** check
    box to output conflicting text as a query.

11. *Optional:*  Override the default query name, and/or type a
    description.

12. Click **OK** to generate and to optionally display the
    non-conflicting and conflicting text queries.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Basic Text and Labels](479273.htm){target="_self"}                   |
|                                                                       |
| [Defining a Label](defining_a_label.htm){target="_self"}              |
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
+-----------------------------------------------------------------------+
