## Insert Text Dockable Control {#t131210 .heading2}

Select **Vector \> Annotation \> Text and Labels \> Insert Text and
Labels \> Insert Text** (GeoMedia Professional) or **Vector \>
Annotation \> Insert Label \> Insert Text** (GeoMedia Advantage and
GeoMedia Essentials) to open the **Insert Text** dockable control. This
dockable control lets you interactively define the content and alignment
of a text placed in the active map window.

### Options {#options .heading3}

**Feature class**

Specify the feature class containing features in which to store the
placed text from the list of all categories, reference features, and
connections available in the GeoWorkspace.

**Alignment**

Specify one of the nine available alignments for the text. The default
alignment is **Center center**.

**Text**

Type the text to be placed.

**Override style**

Select to enable instance-based text symbology. With this option
selected, you can override the legend display parameters for the text
set on the **Style Properties** dialog box.

**Font**

Select the font to be used when placing text.

**Font parameters**

Specify the font style (bold, italic, underlined), color, and size.

**Increment**

Specify to set the increment value for numeric text, which is valid for
all placement modes. If the text is numeric, each time you click to
place text, the text is incremented by the specified interval. The
default increment value is 0.

**Orientation mode**

Specify the orientation mode. The default orientation mode is **Place at
angle**.

**Place at angle**

Select to place text at the angle specified in the **Angle entry** text
box. You can also optionally modify the character spacing to expand or
retract the text string. If you need to control spacing, you can use the
mouse wheel or (+) and (--) keys to increase or decrease the character
spacing.

**Rotate dynamically**

Select to place text, specifying the rotation angle dynamically for each
instance of text placed. You place text with two clicks in the map
window. The first click places the text, while the second click
determines the rotation. You can also optionally modify the character
spacing to expand or retract the text string.  If you need to control
spacing, you can use the mouse wheel or (+) and (--) keys to increase or
decrease the character spacing.

**Place along arc**

Select to place curved text where the curvature of the text string is
defined by a user-defined three-point arc. To place the text string, you
digitize three points to define the curvature of the arc. Upon defining
the third data point, the text will be floating and oriented along the
curvature of the arc. Place a fourth point to place the text. You can
also optionally modify the character spacing to expand or retract the
text string. If you need to control spacing, you can use the mouse wheel
or (+) and (--) keys between the first and third click points to
increase or decrease the character spacing. Using this mode generates a
composite text collection, which lets other parts of the software
recognize the resulting multi-part text as a single composite string
rather than individual characters.

**Place along existing geometry**

Select to place text along an existing geometry. To place the text, type
a single-line text, and then select a linear, area, or compound
geometry. You can control the distance of the text from the geometry and
the spacing of the characters, and influence the smoothness of the flow
of the text. Move the cursor above or below the geometry to get the
appropriate offset distance from the geometry, increasing the
inter-character spacing by using the mouse wheel or (+) and (--)
keys. Tune the resulting text pattern by changing the vertical offset or
by using the up and down arrow keys. Click on the map window or type the
location coordinates to place the text. Using this mode generates a
composite text collection, which lets other parts of the software
recognize the resulting multi-part text as a single composite string
rather than individual characters.

**Angle entry**

Sets the angle for the placement of oriented text when the orientation
mode is set to **Place at angle**. The default angle is 0 degrees.
