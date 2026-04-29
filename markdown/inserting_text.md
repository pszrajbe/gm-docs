##### Inserting Text {#t131208 .heading5}

With **Insert Text**, you can place single and multi-line text
interactively in a map window. To insert text, you must have a
read-write connection containing a Text feature class(es) in which to
store the text. Use the **Feature Class Definition** command to create a
Text feature class. Unlike the label commands, the **Insert Text**
command does not reference the attributes of existing features.\
 \
![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} **Insert Text** honors the **Copy
attributes from previous feature** placement and editing option on the
**[Placement and
Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
.jumptemplate target="_self"}** tab of the **Options** dialog box, which
when turned on and two text features in the same feature class are
placed successively, allows the attributes of the first text feature to
be copied to the second feature.\
 \
Text placement is dynamic, so that you can see characters appear next to
your cursor as you type.  If you change the alignment for the text after
typing your text, you can also see the position of the text change next
to your cursor.  If you want to place multiple copies of the same text,
you can do that with additional mouse clicks.  **Insert Text** is an
interactive mode, and you have to press ESC or click the Select Tool to
return to the select mode.

1.  Select **Vector \> Text and Labels \> Insert Text and Labels \>
    Insert Text (**GeoMedia Professional) or **Vector \> Annotation \>
    Insert Text** (GeoMedia Advantage and GeoMedia Essentials) to open
    the **[Insert
    Text](insert_text_dockable_control.htm "Insert Text Dockable Control"){#h131209
    .jumptemplate target="_self"}** dockable control.

2.  From the drop-down list, select the read-write connection and Text
    feature class in which to store the text.

3.  *Optional:*  Check the **Override style** check box; then define the
    appropriate text symbology.

4.  Accept the default alignment for text placement, or select an
    alternate alignment from the drop-down list.

5.  Enter the first line of text. To create new multi-line text, press
    CTRL+ENTER. As the text is entered, it appears in dynamics on the
    cursor in the active map window.

6.  If you are placing numeric text, you can optionally specify an
    increment value.

7.  Key in the numeric text.  For each click to place text, the number
    is incremented at the specified interval.

8.  Specify the rotation mode.

9.  If you are placing text at an angle, set the angle for text
    placement.  To increase inter- character spacing, press the plus (+)
    key.

10. If placing text at an angle, place the cursor in the appropriate
    location and click to place the text. You can also snap on a
    location, such as a corner or end point.  The cursor will change
    indicating the type of location as you move it across a feature in
    the map window . In addition, you may click multiple times to place
    multiple copies. To increase inter-character spacing, press the plus
    (+) key.  Go to Step 11.

    -OR-

    If placing text using the **Rotate dynamically** option, place the
    cursor in the appropriate location and click to place the text. Then
    move the cursor to rotate the text to the appropriate angle and
    click to accept the angle. To increase inter-character spacing,
    press the plus (+) key.

    -OR-

    If placing text using **Place along arc**, digitize three points to
    define the curvature of the arc. Upon defining the third data point,
    the text will be floating and oriented along the curvature of the
    arc defined.  Click a fourth point to place the text.

    -OR-

If placing text using **Place along existing geometry**, type a single
line of text, click on a linear, area, or compound geometry in the map
window to select it, then click to place the text along the curvature of
the selected geometry.Text placement is dynamic, so that you can see
characters appear next to your cursor as you type.  If you change the
alignment for the text after typing your text, you can also see the
position of the text change next to your cursor.  If you want to place
multiple copies of the same text, you can do that with additional mouse
clicks.  **Insert Text** is an interactive mode, and you have to press
ESC or click the Select Tool to return to the select mode.

1.  Select **Vector \> Text and Labels \> Insert Text and Labels \>
    Insert Text (**GeoMedia Professional) or **Vector \> Annotation \>
    Insert Text** (GeoMedia Advantage and GeoMedia Essentials) to open
    the **[Insert
    Text](insert_text_dockable_control.htm "Insert Text Dockable Control"){#h131209_2
    .jumptemplate target="_self"}** dockable control.

2.  From the drop-down list, select the read-write connection and Text
    feature class in which to store the text.

3.  *Optional:*  Check the **Override style** check box; then define the
    appropriate text symbology.

4.  Accept the default alignment for text placement, or select an
    alternate alignment from the drop-down list.

5.  Enter the first line of text. To create new multi-line text, press
    CTRL+ENTER. As the text is entered, it appears in dynamics on the
    cursor in the active map window.

6.  If you are placing numeric text, you can optionally specify an
    increment value.

7.  Key in the numeric text.  For each click to place text, the number
    is incremented at the specified interval.

8.  Specify the rotation mode.

9.  If you are placing text at an angle, set the angle for text
    placement.  To increase inter- character spacing, press the plus (+)
    key.

10. If placing text at an angle, place the cursor in the appropriate
    location and click to place the text. You can also snap on a
    location, such as a corner or end point.  The cursor will change
    indicating the type of location as you move it across a feature in
    the map window . In addition, you may click multiple times to place
    multiple copies. To increase inter-character spacing, press the plus
    (+) key.  Go to Step 11.

    -OR-

    If placing text using the **Rotate dynamically** option, place the
    cursor in the appropriate location and click to place the text. Then
    move the cursor to rotate the text to the appropriate angle and
    click to accept the angle. To increase inter-character spacing,
    press the plus (+) key..

    -OR-

    If placing text using **Place along arc**, digitize three points to
    define the curvature of the arc. Upon defining the third data point,
    the text will be floating and oriented along the curvature of the
    arc defined.  Click a fourth point to place the text.

    -OR-

If placing text using **Place along existing geometry**, type a single
line of text, click on a linear, area, or compound geometry in the map
window to select it, then click to place the text along the curvature of
the selected geometry.

1.  If the **Copy attributes from previous feature** option on the
    **Placement and Editing** tab is selected, you can place another
    text feature in the same feature class and the attributes from the
    first text feature will be copied to the second text feature.
2.  Type additional text, select another command, or press ESC to end
    the **Insert Text** command and to dismiss the dockable control.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- The software lets you place new text for text feature classes that
  have not been added to the legend; but because the legend controls
  what is displayed in the map window the text will not be displayed
  until you add the legend entry.  Setting the **Automatically add
  legend entries** option on the **[Placement and
  Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920_2
  .jumptemplate target="_self"}** tab of the **Options** dialog box will
  automatically add a legend entry for a text feature class or turn
  display mode on when it is turned off on an existing entry. This
  option is set by default.
- You can optionally use character spacing modifications to expand or to
  retract the text string, except when placing multi-line text.  If
  character spacing is adjusted with the **Place at angle** or **Rotate
  dynamically** mode, a composite text collection is placed as with
  **Place along arc** and **Place along existing geometry**
  modes. Otherwise, a simple multi-character string is placed. You can
  use the mouse wheel and the (+) or (-) keys to increase or to decrease
  the character spacing.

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
