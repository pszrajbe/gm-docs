##### Inserting Labels Interactively in GeoMedia Professional {#t131212 .heading5}

With **Insert Interactive Label** (GeoMedia Professional), you can place
labels for individually selected feature instances. The text for the
label is taken from the attribute values for the selected feature, and
you control the content, layout, and position of the label. Multiple
consecutive labels may be placed. At any time, you can return to the
**Insert Interactive Label** dialog box to change content, placement,
style override options, or feature class to be labeled, by using a right
mouse click in the map window.  To place the label, you must have a
read-write connection containing a Text feature class(es) in which to
store the label.

1.  Select **Vector \> Text and Labels \> Insert Text and Labels \>
    Insert Interactive Label**.

2.  From the **Label features in** drop-down list on the **[Insert
    Interactive
    Label](interactive_label_dialog_box.htm "Insert Interactive Label Dialog Box"){#h131213
    .jumptemplate target="_self"}** dialog box, select the feature class
    or query to be labeled.

3.  From the **Output labels to** drop-down list, select the feature
    class in which you want to place the labels.

4.  To place an attribute variable as the label, click the appropriate
    attribute in the **Attributes** text box. (You can place as many
    attribute variables as you want.)

5.  In the **Layout** text box, optionally enter common text to appear
    with each label field (for example, "The soil type is: \[Soil
    Type\]\").

6.  Select the label **Alignment** from the drop-down list.

7.  Select the label **Orientation** from the drop-down list.

8.  *Optional*: If you selected **Place at angle** in Step 6, type the
    rotation angle in the degrees field.

9.  Select the alignment for the label to define the alignment of each
    label relative to its origin.

10. *Optional*: Select the **Override style** check box, then define the
    appropriate text style settings.

11. Click **OK**.

    The layout definition is displayed dynamically on the cursor for any
    feature highlighted.

12. Select a feature to label.

13. To place the label at a user-defined rotation angle, click to place
    the label.  To increase inter-character spacing, press the plus (+)
    key.

    OR

    To place the label to rotate dynamically, click for the location for
    the label origin; then click for rotation and placement.
     *Optional:*  You can use the mouse wheel or (+) and (-) keys to
    increase or decrease the character spacing.

    OR

    To place the label to orient to geometry, click to identify the
    feature to be labeled at the location where the orientation should
    be calculated; then click to place the label.

    OR

    To place the label along an arc, digitize three points to define the
    curvature of the arc, in the order 1-2-3 (upon defining the third
    data point, the label will be floating and oriented along the
    curvature of the arc defined); then click a fourth point to place
    the label.  *Optional:*  you can use the mouse wheel or (**+**) and
    (-) keys to increase or decrease the character spacing.

    OR

    To place the label using **Place along existing geometry**, type a
    single line of text, click on a linear, area, or compound geometry
    in the map window to select it, then click to place the text along
    the curvature of the selected geometry.  Move the mouse above or
    below the geometry to get the desired offset distance from the
    geometry.  You can tune the resulting label pattern by changing the
    vertical offset or by using the up and down arrow keys. *Optional:*
     You can use the mouse wheel or (+) and (-) keys to increase or
    decrease the character spacing.

14. Repeat Steps 2-12 for any other features to be labeled
    interactively.

15. To make any changes, click the right mouse button while in the map
    window to return to the **Insert** **Interactive Label** dialog box.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- Labeling is restricted to features of the feature class selected on
  the **Insert** **Interactive Labels** dialog box. To label features
  from another feature class, enter the new information on the dialog
  box.
- You can optionally use character spacing modifications to expand or to
  retract the text string, except when placing multi-line text.  If
  character spacing is adjusted with the **Place at angle**, **Orient to
  geometry**, or **Rotate dynamically** mode, a composite text
  collection is placed as with arcs.  You can use the mouse wheel or (+)
  and (-) keys to increase or to decrease the character spacing after
  the second click point and before the fourth click point.
- Multi-line text cannot be inserted in conjunction with the **Place
  along arc** and **Place along existing geometry** orientation mode,
  and the text in excess of the first line is truncated upon selecting
  this mode.
- The **Place along existing geometry mode** is available for labeling
  features from linear, area, and compound feature classes only.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Basic Text and Labels](479273.htm){target="_self"}                   |
|                                                                       |
| [Defining a Label](defining_a_label.htm){target="_self"}              |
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
