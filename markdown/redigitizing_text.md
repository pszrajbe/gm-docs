##### Redigitizing Text in GeoMedia Professional {#t131954 .heading5}

**Redigitize Text** (GeoMedia Professional) lets you redigitize a single
text point geometry or curved text (that is, a composite text
collection) while retaining its identity and attributes.  Curved text is
represented as an ordered collection of text point geometries in which
each text point geometry represents a single character placed at a
different location and possibly with a different orientation.  The
following text collection types exist:  text placed along an arc, text
placed along an existing geometry, or text placed with increased
character spacing where each character is a component of the collection,
and text labeling multiple geometry in a collection, such as the islands
of Hawaii, where each island name is a text component.

This command lets you perform textual editing of such a curved text
representation.  For example, the textual editing may change the number
of characters in the curved text as the result of the addition or
deletion of text characters.  Or it is possible that an individual text
character may have been moved or spun.  The resulting geometry curvature
of such curved text may either lose the display fidelity or may not
properly undulate with the shape of the geometry for which it was
initially placed.  This command supports resolving these problems by
letting you redefine geometry curvature and location using an existing
geometry or a user-defined arc.

**Redigitize Text** distributes each character in the text string so as
to undulate along the geometry, orienting each character as required.
 This command honors the alignment of the input text string.  However,
for better display, the resulting text string is always centered
horizontal, aligned by allowing all three vertical alignments (Top,
Center, Bottom) when the resulting output is a composite text
collection.  For example, an input text string with Top left or Top
right alignment is converted to Top center after redigitizing.

This command deals only with the location, curvature, and
inter-character spacing of the selected text geometry, and it does not
support redigitizing a multi-line text.  You can specify any existing
linear or area geometry or define an arc for redistributing the text
along.

Selecting **Vector \> Annotation \> Text and Labels \> Modify Text and
Labels \> Redigitize Text** displays its menu for you to choose among
three placement modes:

• **Place at point**

• **Place along arc**

• **Place along existing geometry**

The **Place at Point** placement mode lets you change the location,
control the inter-character spacing, and convert a composite text
collection to a single text point geometry.  In the case of redigitizing
a single text point geometry, the orientation is preserved.  When you
redigitize a composite text collection, it is converted to a single text
point geometry with an orientation of zero.

The **Place along arc** placement mode lets you replace the curvature of
the text geometry with the curvature defined by a user-defined
three-point arc.  This mode supports **Start Point, Point on Edge, End
Point (1-2-3)** arc placement.  You should digitize the three points to
define the curvature of the arc in this order.  Upon defining the third
data point, the text is shown in dynamics oriented along the curvature
of the arc defined.  This command responds to mouse moves by floating
the text dynamics accordingly.  Clicking a fourth point places the text
at that point.

The **Place along existing geometry** placement mode lets you select an
existing geometry so that the text is undulated along the selected
geometry and is shown in dynamics.  You can place the text at the
location of your choice, undulating the text along the geometry that was
selected.  While showing dynamics, the position of the text is to the
right of the mouse location.  This mode is always enabled and is
selected by default when you first start the command in a session.

If the geometry used for redigitizing is small in its length or if it
cannot accommodate the entire text string for a given inter-character
spacing, the orientation of those additional characters is defined using
the last two points in the input geometry.

While redigitizing text, you can use the **+** and **--** keys to
decrease or increase smoothing.  The command also accepts key-ins from
the **Precision Coordinates** control.  Additionally, you can use
Backspace to revert the workflow to the previous state.  For example,
after selecting a geometry (for place along), pressing Backspace clears
the current geometry selection and prompts you to select the geometry
again to place along. While redigitizing the text, you can control
inter-character spacing by using the mouse wheel or the **+** and **--**
keys.

1.  Select a text feature to digitize.

    OR

    Select **Vector \> Annotation \> Text and Labels \> Modify Text and
    Labels \> Redigitize Text**; then select a text feature to digitize.

2.  Select an existing geometry to place text along.

3.  If you have selected a standard or nested text collection, select an
    individual item in the collection that is to be redigitized.

4.  Select the placement mode.

5.  If you selected **Place at point**, click in the map window to
    define the point.

    OR

    If you selected **Place along arc**, click in the map window to
    define the beginning of the arc; then click to approximate the
    center of the arc.  To indicate the end of the arc, click in the map
    window at the appropriate location.

    OR

    If you selected **Place along existing geometry**, click on an
    existing geometry in the map window.  The text is then shown in
    dynamics, undulating along the selected geometry.

6.  Click to place the text.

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
| [Editing Text](editing_text.htm){target="_self"}                      |
|                                                                       |
| [Inserting Leader Lines](inserting_leader_lines.htm){target="_self"}  |
|                                                                       |
| [Resolving Text                                                       |
| Conflicts](resolving_text_conflicts.htm){target="_self"}              |
+-----------------------------------------------------------------------+
