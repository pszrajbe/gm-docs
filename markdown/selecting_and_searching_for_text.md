##### Selecting and Searching for Text {#t131951 .heading5}

**Select Text** lets you define the criteria to use to search for
graphic text features, performing the search as you can for text in a
Microsoft Word file, according to any combination of their text string
and various style properties, and then selecting text features.  This
command uses a combination of both text string and style characteristics
on all the displayed graphic text legend entries within the legend of
the active map window.  

In addition, when you specify a text string as a selection criteria, you
can use wild cards to perform sub-string selection.  If you do not use a
text string, the search is based on style alone; if you do not specify
style characteristics, the search is based on the text string alone.  In
the search, this command finds those text feature instances displayed in
the map window that match the specified search criteria.  The search
results are output to a new select set, whose rich text format
parameters (color, font, size, and so forth) you can edit.  You can then
immediately use this select set as input to other commands, such as
**Edit Text** or **Delete**.

For those features with override style, selection is performed using the
rich text format information available in them.  In the case of plain
text, the default style property information of the corresponding legend
entry is used.  For those features with override style, the command
assumes that the rich text style information is constant for the whole
text and always uses the rich text style of the first character.

When an input geometry contains a standard text collection, the geometry
is selected if at least one of the items in the collection matches the
selection criteria.

Select **Home \> Selection \> Select \> Select by Text** or **Vector \>
Selection \> Select \> Select by Text** to open the **[Select
Text](select_text_dialog_box.htm "Select Text Dialog Box"){#h131952
.jumptemplate target="_self"}** dialog box.

1.  Type a text string in the **Text** field, or select a recently used
    text string from the drop-down list.

2.  Click the **Match entire text** check box to check it and to select
    in the search those graphic text features whose text is an exact
    match with the text string entered in the **Text** field.

    OR

    Click the **Use wildcards** check box to check it and to specify
    certain special characters in the **Text** field that are to be
    treated as wildcards in the search, and which will therefore perform
    pattern matching using both regular characters and wildcard
    characters.

3.  *Optional:*  Apply style settings to the text.

4.  Click **OK** to use the specified search criteria to match with each
    graphic text in the legend entry and to add each matching item to
    the select set.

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
