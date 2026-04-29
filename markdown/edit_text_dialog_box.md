## Edit Text Dialog Box {#t131957 .heading2}

Select **Vector \> Annotation \> Text and Labels \> Modify Text and
Labels \> Edit Text** to open the **Edit Text** dialog box. This dialog
box lets you interactively edit the content and alignment of text.

### Dialog Box Options {#dialog-box-options .heading3}

**Text**

Displays the content of the currently selected text feature(s). If a
single feature is selected for editing, this field displays the text of
that feature. If multiple features are selected, text is displayed only
if it is common across all selections. If no common text is detected,
the text field is left blank. Leaving it unchanged will leave the text
values of the selected feature unmodified. If multiple features are
selected, changing the text and selecting **OK** will change all of the
features to the new text string.  When editing the text in this text
box, press CTRL+ENTER to create a new line, dropping the cursor one line
in the text box.  Note that you cannot enter a new line when the current
text item is a composite text.

**Alignment**

Displays the alignment of the currently selected text feature(s). Use
the drop-down list to change the text alignment. If a single feature is
selected for editing, this field displays the alignment of that feature.
If multiple features are selected, the alignment is displayed only if it
is common across all selections. If no common alignment is detected, the
alignment field is left blank. Leaving it unchanged will leave the
alignment values for the selected features unmodified.  Changing the
alignment values and selecting **OK** will change all of the features to
the new alignment value.

**Override style**

Select to change the style of the selected text features from that
defined for the legend entry.  This allows you to have different styles
for text without having to generate new legend entries for each style
variation.  When this option is selected, the entire text string in the
**Text** field is placed with instance-based symbology, and the active
symbology setting for text format (bold, italic, or underline), color,
size, and font override the legend display parameters set on the **Style
Properties** dialog box for the selected feature class.  When the dialog
box is opened, this check box will be checked if all the selected text
instances are Rich Text, and it will be unchecked if all the selected
text instances are not Rich Text.  If you select a mixture of text
features with some of them Rich Text and others being the normal text,
then the Override style option remains in a neutral state, and all the
symbology settings are disabled.  The following symbology settings are
enabled only when the **Override style** check box is checked.

**Bold**

Sets the active text string to bold.  When the dialog box is opened,
this button appears as pressed if all the selected text instances are
bold, and will be in an unpressed state if all the selected text
instances are not bold.  However, this button will be in a neutral state
if some of the selected text instances are bold and some are not.
 Leaving it unchanged will leave the bold parameter of text features
unmodified.  Changing its state and selecting **OK** will change all of
the selected features with this modified state.

**Italic**

Sets the active text string to italic.  When the dialog box is opened,
this button appears as pressed if all the selected text instances are
italic, and will be in an unpressed state if all the selected text
instances are not italic.  However, this button will be in a neutral
state if some of the selected text instances are italic and some are
not.  Leaving it unchanged will leave the italic parameter of text
features unmodified.  Changing its state and selecting **OK** will
change all of the selected features with this modified state.

**Underline**

Sets the active text string to underline.  When the dialog box is
opened, this button appears as pressed if all the selected text
instances are underlined, and will be in an unpressed state if all the
selected text instances are not underlined.  However, this button will
be in a neutral state if some of the selected text instances are
underlined and some are not.  Leaving it unchanged will leave the
underline parameter of text features modified.  Changing its state and
selecting **OK** will change all of the selected features with this
modified state.

**Color**

Sets the active text color.  When the dialog box is opened, this button
appears as pressed if all the selected text instances are of the same
color; then that color is displayed on the button.  However, this button
will be in a neutral sate if selected text instances are of different
colors showing an image having mixed colors.  Leaving it unchanged will
leave the color of text features unmodified.  Changing the color and
selecting **OK** will change all of the selected features with this
modified.

**Size**

Sets the active font size.  When the dialog box is opened, this field
contains the size of the selected text instances if all the text
instances  are of the same size.  However, this field is left blank when
the selected text instances are of different size.  Leaving it unchanged
will leave the size of text features unmodified.  Changing the size and
selecting **OK** will change all of the selected features with this
modified size.

**Font**

Sets the active font.  When the dialog box is opened, this field
contains the font name of the selected text instances if all the text
instances are of the same font.  However, this field is left blank when
the selected text instances are of different font.  Leaving it unchanged
will leave the font of text features unmodified.  Changing the font and
selecting **OK** will change all of the selected features with this
modified font.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If a single feature whose geometry
is a text collection (including curved text) is selected for editing,
text is displayed only if it is common across all items in the
collection.  If no common text is detected, the text field is left
blank.  Leaving it unchanged will leave the text values of the selected
feature unmodified.  Changing the text and selecting **OK** will change
all of the members of the collection to the same new text string.
