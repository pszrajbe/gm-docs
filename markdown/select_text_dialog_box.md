## Select Text Dialog Box {#t131953 .heading2}

The **Select Text** dialog box, opened from the **Home \> Selection \>
Select \> Select by Text** or **Vector \> Selection \> Select \> Select
by Text** command, allows you to define the criteria for searching for
and selecting graphic text features.

### Dialog Box Options {#dialog-box-options .heading3}

**Text**

Type a text string you want to search for, or select a recently used (in
your current session) string from the drop-down list.  Note that the
search is not based on a case-sensitive text string.

**Match entire text**

Select this box to select those graphic text features whose text is an
exact match with the string entered in the Text field.  When this check
box is unchecked, the selection is based on sub-string matching.

**Use wildcards**

Select this check box to specify that any of the following special
characters that are entered in the **Text** field are treated as
wildcards and to perform pattern matching using both regular characters
and wildcard characters as specified in the **Text** field.  Regular
characters must exactly match the characters specified in the character
string.  Wildcard characters, however, can be matched with arbitrary
fragments of the character string based on the wildcard character used,
as detailed below.  This option supports only wildcards recognized by
GeoMedia, which are the following:

- \% Zero or more characters
- \_ Any Character
- \[\] Any Character in range
- \[\^\] Any Character not in range

When this option is checked, the **Match entire text** check box is
disabled automatically, and it cannot be checked.  This option is
enabled only if the **Text** field is not empty.

**Style**

**Bold/Italic/Underline**

Press each button as needed to apply the bold, italic, or underline
style characteristic to the text.  Each time the dialog box is opened,
these buttons are not selected (pressed) by default.

**Color**

Click to open the
**[Color](color_dialog_box.htm "Color Dialog Box"){#h130902
.jumptemplate target="_self"}** dialog box and to select a color for the
text.

**Font size**

Enter the required font size for defining the selection criteria, or
select a size from the drop-down list.  The value must be in the range
of 1-99.  Fractional fonts may be entered.

**Font name**

Select a font from a drop-down list for defining the selection criteria.
