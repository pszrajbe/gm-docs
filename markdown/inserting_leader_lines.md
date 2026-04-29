##### Inserting Leader Lines {#t131958 .heading5}

**Insert Leader Line** lets you place leader lines/leader terminators
for label queries in the second part of a two-step workflow that
includes the **[Insert
Label](defining_a_label.htm "Defining a Label"){#h131717 .jumptemplate
target="_self"}** command.  In the first step of the workflow, you use
**Insert Label** and select the **Enable leader lines** option to set up
the leader line feature class and leader terminator query and to
establish the underlying relationships between these feature
classes/queries.  In the second step, you use **Insert Leader Line** to
place the leader lines and terminators.  Upon placement, the orientation
of the leader terminator and the label alignment setting are calculated
automatically.  This command honors snaps and autopan, and in GeoMedia
Professional and GeoMedia Advantage, the **Undo** command and precision
key-ins.

A leader line is composed of a minimum of two vertices, a start point,
and an end point.  The start point coincides with the coordinates used
to define the placement of the leader terminator.  It is the first point
you digitize and is the point nearest the original label feature.  The
end point coincides with the coordinates of the last vertex digitized,
and this point is used to define the placement of the new position of
the label at the end of the leader line.

1.  In a map window with the leader line feature class and leader
    terminator query set up through the **Insert Label** command, select
    the appropriate query label.

2.  Select **Vector \> Text and Labels \> Insert Text and Labels \>
    Leader Line**.

3.  Place the point nearest the labeled feature to begin digitizing the
    leader line.

    As you move from the start point, a dynamic line segment is
    displayed; and the leader terminator is dynamically displayed,
    taking into account the calculated orientation.  The label position
    remains fixed until the second point is digitized.

4.  Place any additional leader line vertices.

    After the second point has been placed, the leader terminator is
    placed in dynamics using the calculated orientation.  The label is
    displayed in dynamics at the cursor using the alignment calculated
    on the segment.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Pressing BACKSPACE
    removes the previously placed vertex, including the first point
    placed.  Pressing ESCAPE before completing the leader line
    digitizing opens a dialog box that asks if you want to discard the
    current feature.  Click **Yes** to return to the start point (Step
    3).  Click **No** to return to the previous digitizing state.

5.  Double click to end the leader line.

    -OR-

    Open the right-click menu with the following options:

    - End feature - Ends the leader line.
    - Cancel feature - Same affect as pressing ESCAPE.

    Dynamics are turned off, and the leader line is displayed from start
    point to end point.  The dynamic label is turned off, and the label
    is moved from the start point to the end point using the appropriate
    calculated alignment setting.  The rotation of the leader terminator
    is calculated, and the newly rotated leader terminator is displayed.

###  {#section .heading3}

Moving Labels with Insert Leader Line

**Insert Leader Line** also lets you move labels you have already placed
with the **Insert Label** command.

**If a label has not previously been moved using Insert Leader Line:**

1.  In a map window, turn off the corresponding leader line feature
    class and leader terminator query in the legend.

2.  Select the appropriate query label.

3.  Select **Vector \> Text and Labels \> Insert Text and Labels \>
    Leader Line**.

4.  Place a start point; then place as many vertices as necessary until
    the label is in the correct new location.

    After the second point has been placed, the label is displayed in
    dynamics at the cursor, using the alignment calculated on the
    segment.

5.  Double click to set the label in its new location.

    The dynamic label is turned off, and the label is moved from the
    start point to the end point using the appropriate calculated
    alignment setting.

**If a label has previously been moved using Insert Leader Line:**

1.  In a map window, turn on the corresponding leader line feature class
    in the legend.

2.  Select the appropriate query label\'s leader line

3.  Select **Vector \> Geometry \> Edit Geometry**.

4.  Select the **endpoint** vertex, and drag it to its new
    location. Exit the edit command.

    After the endpoint has been moved to its new location, the label is
    displayed in dynamics, using the position.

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
| [Resolving Text                                                       |
| Conflicts](resolving_text_conflicts.htm){target="_self"}              |
+-----------------------------------------------------------------------+
