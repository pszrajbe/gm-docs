### Define Parsing Rules Utility Tabs {#t121524 .heading3}

The **Define Parsing Rules Utility** dialog box contains five tabs,
which in turn contain subtabs and dialog boxes.  The first three tabs
(**Tokens**, **Training Data**, and **Output**) let you define the
parsing rules.  The **Description** tab lets you type and review a
description of the parsing rules, and the **Testing Data** tab lets you
test the active parsing rules (that is, the parsing rules being edited)
on a large amount of data.

### Tokens Tab {#tokens-tab .heading3}

The **Tokens** tab displays all the tokens of the active parsing
rules. For each token, its **Name**, **Type**, and **Description** are
shown in the tab grid.  You can add, edit, delete, or rearrange tokens
on this tab through the command buttons at the bottom left of the dialog
box.

![](o121525.png){#f121525 .hgdalloutputslinkedgeomediatemplate
height="614" width="600" vspace="0" hspace="0" align="bottom"
border="0"}

### Tokens Tab Command Buttons {#tokens-tab-command-buttons .heading3}

![](o121526.png){#f121526 .hgdalloutputslinkedgeomediatemplate
height="56" width="145" vspace="0" hspace="0" align="bottom" border="0"}

**Add**---Lets you add a new token when you click this button, press
INSERT while input focus is on the grid, double-click the special final
row in the grid, or press ENTER while focus is on that final row.  This
displays the blank **Token** dialog box for you to enter all the
parameters for the new token, which is then added just above the
selected one.

**Properties**---Lets you edit a token.  You select the appropriate
token in the grid and then click this button or press ENTER.  The
**Token** dialog box is populated with the selected token parameters for
you to make changes as needed.

**Delete**---Lets you delete a token.  You select the appropriate token
in the grid and then click this button or press DELETE.   When deleting
a token, the following may occur:

- You cannot delete a token if it referenced by another token, called a
  reference token.
- It is possible that the token to be deleted is used in some training
  samples and/or some output entities (in practice this is true for most
  of the tokens).  When such a token is deleted, the corresponding
  training samples/output entities are altered.  Training samples that
  use this token are deleted.  For every output entity involved, the
  token is removed from the entity's list of required tokens and from
  each of the entity's output elements.  If this token was the only
  required token for the output entity, the entire entity is deleted.
   You are prompted for confirmation to perform this deletion.
- If neither case applies, you can safely delete the token.  You are
  prompted for confirmation to prevent accidental deletion.

**Move Up**/**Down**---Lets you reorder the tokens within the grid.  The
order is essential because the system does not support forward
references.  Therefore, a reference token definition can refer only to
tokens residing above it in the grid.

### Token Dialog Box {#token-dialog-box .heading3}

The **Token** dialog box lets you create and change tokens through the
**General** tab for all types of token definitions.  There are also
different sets of tabs, as described in this topic, for every type of
token definition, letting you set and change  type- specific parameters.

![](o121527.png){#f121527 .hgdalloutputslinkedgeomediatemplate
height="445" width="422" vspace="0" hspace="0" align="bottom"
border="0"}

#### General Tab (Token Dialog Box) {#general-tab-token-dialog-box .heading4}

**Name**---Contains the name of the token being edited.  This name must
be unique, and it can consist of letters, numbers, and underscores (\_).
 Its length cannot exceed 31 characters.

**Type**---This drop-down list contains all possible types of token
definitions (**Dictionary**, **Characters**, **Pattern**, **External
Rules**, and **Reference**). When you select a token type, additional
tabs specific to that type are displayed.

**Description**---Contains a description of the token to serve as
documentation.  The **Description** column on the **Tokens** tab
displays only the first line of the entered text.

#### Dictionary Tab (Token Dialog Box) {#dictionary-tab-token-dialog-box .heading4}

The dictionary token type can contain only predefined values.  These
values are enumerated in the dictionaries.  These dictionaries can be
embedded in the parsing rules and/or can reside in the separate CSV
file.  Every item in the dictionary has a standard form and aliases.
 All aliases can be standardized to their standard form on output.

This tab displays and allows editing of the dictionary token's entries
stored within the parsing rules file.  This tab contains a new entry
field, grid of all dictionary entries, and associated buttons.  The
first grid column contains the standard form of the entry, while the
others contain alternative values (named as **Alias #1**, **Alias #2**,
and so forth).

![](o121528.png){#f121528 .hgdalloutputslinkedgeomediatemplate
height="445" width="422" vspace="0" hspace="0" align="bottom"
border="0"}

**Add**---Lets you add a dictionary entry.  You first type the standard
form and alternative values in the Add dictionary entry field, using a
comma as a delimiter.  You then press ENTER while the input focus is on
the field, or you click this button to the right of the field.  This
processes the entry according to the preprocessing options (the field is
updated) and adds the entry to the bottom of the grid. If any of the
entered items violate the uniqueness constraint, the whole entry is not
added.

If any of the entered items violate the uniqueness constraint, the whole
entry will not be added. In this case, you are notified that the entry
already exists in the dictionary and the entry with duplicated items is
selected in the entries list. If an alias or a standard form contains
commas or double quotes, it should be specified according to the
following rules defined for comma-separated values strings to avoid
ambiguity:

- An alias or a standard form containing a comma or double quotes should
  be quoted.
- A quote within an alias or a standard form must be ended with an
  additional quote immediately preceding the literal quote.

Otherwise, you are notified that this is not a valid comma-separated
values string.

**Properties**---Lets you edit a dictionary entry.  You first select the
appropriate entry in the grid, and then press ENTER while input focus is
on the grid, or click **Properties** (the first button under the grid),
or double-click the entry in the grid to display the **Dictionary Entry
Properties** dialog box on which you can change the entry as needed in
the **Edit dictionary entry** field.

![](o121529.png){#f121529 .hgdalloutputslinkedgeomediatemplate
height="113" width="423" vspace="0" hspace="0" align="bottom"
border="0"}

The entry is shown with the current preprocessing options applied. On
clicking **OK**, or the field\'s losing focus, the preprocessing options
are reapplied. If any of the entry items violate the uniqueness
constraint, the whole entry is not added, and an error message is
displayed.

**Delete**---Lets you delete a dictionary entry.  You select the
appropriate entry in the grid; then press DELETE, or click this button.

**Move Up** and **Move Down**---Let you reorder the tokens within the
grid.  The order is not important.

**Import**---Provides an alternative way to add entries to a dictionary,
importing from a CSV file.  Clicking this button displays the **External
Dictionary** dialog box.

**Export**---Allows saving all dictionary items to a CSV file.  The file
is saved in UTF-8 encoding with byte-order mark (BOM), and the comma is
used as a list separator.  Clicking **Export** displays the standard
Windows Save As dialog box titled **Export Dictionary** with the default
folder being the folder containing the active parsing rules.  If the
active parsing rules were not saved before, the default folder is the
*GeocodingModels\\AddressParsingRules* folder under the parent folder of
the location of the utility executable.

The entries are written to the file as they are shown in the list; the
current preprocessing options are not applied on export. If the exported
file is used as an external dictionary in parsing rules that are
referenced from some geocoding model, preprocessing options defined in
the geocoding model are applied on loading parsing rules into the
parsing object.

##### External Dictionary Dialog Box {#external-dictionary-dialog-box .heading5}

![ExtDictionary(Import) New](o218840.png){#f882857
.hgdalloutputslinkedgeomediatemplate height="171" width="477" vspace="0"
hspace="0" align="bottom" border="0"}

**File**---Contains the location of the file (CSV) with dictionary
items.  You can type the filename in this field or use **Browse** to
locate it interactively.  Browse displays the standard Windows Open
dialog titled **Choose External Dictionary** with the default folder
being the folder containing the active parsing rules.  If the active
parsing rules were not saved before, the default folder is the
*\\GeocodingModels\\AddressParsingRules* folder under the parent folder
of the location of the utility executable.

**Encoding**---Contains all encodings supported by the system and a
special value **Autodetect**, the default.  The encoding autodetection
works as follows:  if the Byte Order Mark (BOM) is present in the
beginning of a file, it defines the encoding (utf-7, utf-8, or utf-16).
 Otherwise, the file is assumed to be in local code page encoding.

![](o121531.png){#f121531 .hgdalloutputslinkedgeomediatemplate
height="187" width="380" vspace="0" hspace="0" align="bottom"
border="0"}

**Separator**---Contains a single character used as an item separator in
the specified CSV file.  The default value is the system-default list
separator character.

**OK**---Adds all entries from the selected file with the current
preprocessing options applied to the end of the dictionary. If some
entries in the file have items that violate the uniqueness constraint,
they are skipped, and an error message is displayed.

Another possible use of the Import capability is to apply the current
preprocessing options to an existing dictionary. To do this, you would
export the dictionary to a .*csv* file and then import it with 'UTF-8'
encoding and a comma separator.

#### External Dictionaries Tab (Token Dialog Box) {#external-dictionaries-tab-token-dialog-box .heading4}

This tab displays and allows editing of the list of all external
dictionaries for a dictionary token definition.  These dictionaries are
not stored within the parsing rules file.  Only the corresponding
filenames are kept, permitting sharing of dictionaries among different
sets of parsing rules.

![](o121532.png){#f121532 .hgdalloutputslinkedgeomediatemplate
height="445" width="423" vspace="0" hspace="0" align="bottom"
border="0"}

**Add**---Lets you add a new external dictionary reference for the
token.  You press INSERT while the input focus is on the list, click
this button, double-click the uppermost empty row in the list, or press
ENTER while focus is on that row.  This displays the blank **External
Dictionary** dialog box on which you can set the parameters of the new
external dictionary. The external dictionary is added above the
currently selected one.  Only the dictionary filename is shown in the
list, and the encoding and the list separator character are stored
internally.

**Properties**---Lets you edit an external dictionary reference. You
first select the appropriate entry in the list; then press ENTER or
click this button.  This displays the **External Dictionary** dialog box
populated with the selected external dictionary parameters, which you
can change as needed.

**Delete**---Lets you delete an external dictionary reference.  You
select the appropriate entry in the list; then press DELETE or click
this button.

**Move Up**/**Down**---Lets you reorder external dictionaries within a
list.  The order of imports might be important if the imported files
contain some duplicate entries.

**External Dictionary Dialog Box**

This dialog box lets you to set up parameters for the external
dictionary of the dictionary token type.

![ExtDictionary New](o218841.png){#f882859
.hgdalloutputslinkedgeomediatemplate height="171" width="477" vspace="0"
hspace="0" align="bottom" border="0"}

**File**---Contains the location of the external dictionary file (CSV).
 You can type the filename in this field or use **Browse**.  The utility
tries to convert the absolute filenames into the relative ones.  For
example, if all files (the generated parsing rules and all external
dictionaries) are located in the same folder, it is safe to move all
these files to another folder; the parsing rules remain valid.

**Browse** displays the standard Windows Open dialog box titled **Choose
External Dictionary** with the default folder being the folder
containing the active parsing rules.  If the active parsing rules were
not saved before, the default folder is the
\\GeocodingModels\\AddressParsingRules folder under the parent folder of
the location of the utility executable.

**Encoding**---Contains all encodings supported by the system. You can
select one of these encodings from the drop-down list or type another
encoding name in the field.  If the encoding is left blank, the encoding
is not specified explicitly in the parsing rules file, and the parsing
system auto-detected the file encoding while loading parsing rules in a
following way:  if the Byte Order Mark (BOM) is present in the beginning
of a file, it defines the encoding (utf-7, utf-8, or utf- 16).
 Otherwise, the file is assumed to be in local code page encoding.
 Because the local code pages can differ on different computers, it is
better to specify the file encoding explicitly.

![](o121534.png){#f121534 .hgdalloutputslinkedgeomediatemplate
height="187" width="381" vspace="0" hspace="0" align="bottom"
border="0"}

**Separator**---Contains a single character used as an item separator in
the specified CSV file.  The default value is the system-default list
separator character.

**OK**---Stores all entered parameters in the active parsing rules.

#### Characters Tab (Token Dialog Box) {#characters-tab-token-dialog-box .heading4}

The panel displays and allows editing of the allowed characters for the
characters token type. The allowed characters are defined by
enumeration. There are several predefined sets of characters listed in
the read-only **Allowed characters** list. The \"Predefined Sets of
Characters\" topic contains technical details about predefined sets of
characters. Any other characters, as well as character intervals, can be
typed in the **Others** field. This field is enabled only if the
corresponding check box is checked. Character interval is defined by the
first and the last characters (in standard Unicode encoding) separated
with two dots (**..**). The **All allowed characters** field enumerates
all allowed characters (not character ranges) for the token and lists
the total number of the allowed characters in its title. The
preprocessing options are applied to the individual characters and
character ranges before expanding character intervals in both the
**Allowed characters** list and the **Others** field. Preprocessing
options are applied to the contents of the **Others** field once the
focus is shifted from the field, and to the contents of the **All
allowed characters** field with every change in either the **Others**
field or in the **Allowed characters** list.

![TokenCharacters New](o218842.png){#f882862
.hgdalloutputslinkedgeomediatemplate height="445" width="437" vspace="0"
hspace="0" align="bottom" border="0"}

**Allowed characters**---There are several predefined sets of characters
that can be included using the corresponding check boxes:  **Latin
capital letters**, **Digits**, **Space** **characters**, and others.

**Others**---Lets you type any other characters, as well as character
intervals, in the corresponding field.

**All allowed characters**---Enumerates all allowed characters (not
character ranges) for the token.  If some character range is defined
incorrectly (this is the case if the string starts with double dots, for
example, '..GT'), ends with double dots (for example, 'A..'), or if the
code of the first letter in the range is greater than the code of the
last letter (for example 'Z..S'), this field contains the message
**Invalid character sequence specified**.

#### Character Groups Tab (Token Dialog Box) {#character-groups-tab-token-dialog-box .heading4}

This tab defines groups of characters that have to be considered
equivalent within the characters token samples (these samples are
defined on the **Samples** tab).  There are three types of groups:
 initial-position group (**I**), transition group (**T**), and
final-position group (**F**).

![](o121536.png){#f121536 .hgdalloutputslinkedgeomediatemplate
height="445" width="423" vspace="0" hspace="0" align="bottom"
border="0"}

**I**---The initial-position group, along with samples defined on the
**Samples** tab, determines which characters can appear as the first
character of the token.  For example, if the '125' sample is present in
the **Samples** tab, the token can contain strings started with
'1'. Because the '1' character takes part in the '1..9' initial-
position group, the token can also contain strings that start with '2',
'3', .. '9'.

**T**---The transition group determines which characters can follow some
other character.  In the same example it follows that '2' can follow
'1', and '5' can follow '2'.  As these characters take part in the
'1..9' transition group, it follows that any number except 0 can follow
any number except 0.  Thus, the token can take, for example, such
strings as:  '425', '65435', '5', and so forth.

**F**---The final-position group, along with samples defined on the
**Samples** tab,  determines which characters can appear as the last
character of the token. In the same example, the token can contain
strings that end with '5'.  As the '5' character takes part in the
'1..9' final-position group, the token can also contain strings ended
with '1', '2', '3', .. '9'.  Thus, the token can take, for example, such
strings as:  '428', '65433', '6', and so forth.

**Add**---Lets you add a character group.  You press INSERT while input
focus is on the list, or click this button to display the blank
**Character Group** dialog box.  You can enter all the parameters for
the new group in this dialog box.  The new group is then added above the
currently selected one.

**Properties**---Lets you edit a character group.  You select the
appropriate group in the list; then press ENTER or click this button to
display the **Character Group** dialog box populated with the current
group parameters, which you can change as needed.

**Delete**---Lets you delete a character group.  You select the
appropriate group in the list; then press DELETE or click this button.

**Move Up**/**Down**---Lets you rearrange character groups in the list.
 The order is not important.

**Character Group Dialog Box**

You use this dialog box to define a character group for a generic token.

![CharacterGroup New](o218843.png){#f882864
.hgdalloutputslinkedgeomediatemplate height="314" width="406" vspace="0"
hspace="0" align="bottom" border="0"}

**All characters**---Read-only list of all character sets currently
selected on the **Characters** panel of the **Token** dialog box and the
characters defined in the **Others** field.

**Group characters**---Set of characters that comprises the group
(character intervals might be specified in the same way as on the
**Characters** tab). The field content can be changed in the following
ways:

- By editing the characters or character intervals directly in the
  field.
- By selecting a character set in the list and double clicking it,
  pressing ENTER, or clicking the down-arrow button. The selected
  characters are inserted into the field at the cursor position.

The characters are shown with the current preprocessing options applied.
On clicking **OK**, or the field\'s losing focus, the preprocessing
options are reapplied. The field cannot be left blank.

**Group position**---These check boxes (**Initial**, **Transition**, and
**Final**) specify which of the groups apply.  You must check at least
one.

#### Samples Tab (Token Dialog Box) {#samples-tab-token-dialog-box .heading4}

This tab displays and allows editing of the samples for the characters
token from a list of all samples for the token.

![](o121538.png){#f121538 .hgdalloutputslinkedgeomediatemplate
height="445" width="422" vspace="0" hspace="0" align="bottom"
border="0"}

**Add**---Lets you add a new sample.  You first press INSERT while input
focus is on the list, click this button, double-click the uppermost
empty row in the list, or press ENTER while focus is on that row.  This
displays the blank **Sample Properties** dialog box on which you can
enter a new sample.  The new sample is then added above the currently
selected one.

**Properties**---Lets you edit a sample.  You first select the
appropriate sample in the list and then double click it, press ENTER, or
click this button to display the same **Sample Properties** dialog box
populated with sample text, which you can change as needed. The text is
shown with the current preprocessing options applied. On clicking **OK**
, or the field\'s losing focus, the preprocessing options are reapplied.
The field cannot be blank.

![](o121539.png){#f121539 .hgdalloutputslinkedgeomediatemplate
height="113" width="423" vspace="0" hspace="0" align="bottom"
border="0"}

**Delete**---Lets you delete a sample.  You select the appropriate
sample in the list, and then press DELETE or click this button.

**Move Up**/**Down**---Lets you rearrange samples within the list.  The
order is not important.

#### Replacements Tab (Token Dialog Box) {#replacements-tab-token-dialog-box .heading4}

This tab displays and allows editing of the list of replacement rules
for the characters and pattern token. These rules define the
standardization applied to the token value.

![](o215708.png){#f215708 .hgdalloutputslinkedgeomediatemplate
height="445" width="422" vspace="0" hspace="0" align="bottom"
border="0"}

For every replacement rule the following information is shown in the
grid:

**W**---Whole words flag indicates whether only whole words are matched
by the rule.

**R**---Regular expression flag indicates whether it is a simple string
substitution or a regular expression-based replacement.

**G**---Global flag indicates whether only the first occurrence is
replaced or the replacement is global.

**Add**---To add a new replacement rule, press INSERT while input focus
is on the list, click **Add**, double click and the uppermost empty row
in the list, or press ENTER while focus is on that row. The blank
**Replacement Rule** dialog box centered within the parent window will
appear. All parameters for the new replacement rule can be entered in
the dialog box. The new replacement rule will be added above the
currently selected one.

**Properties**---To edit a replacement rule, select it in the list, then
double click on it, press ENTER, or click **Properties**. The same
**Replacement Rule** dialog box is displayed, but filled with current
replacement parameters, which may be modified as needed.

The contents of the **Find what** and **Replace with** fields are shown
with the current preprocessing options applied. If the **Regular
expression** check box is checked, the character classes' abbreviations
(\\d, \\S, and so forth - See the \"Regular Expressions for the Utility
and Parsing System\" topic for a full list.) are not affected by the
preprocessing. On clicking **OK** or the field\'s losing focus, the
preprocessing options are reapplied.

![Replacement New](o218847.png){#f882866
.hgdalloutputslinkedgeomediatemplate height="179" width="366" vspace="0"
hspace="0" align="bottom" border="0"}

**Delete**---To delete a rule, select it in the list, then press DEL or
click **Delete**.

**Move Up/Down**---Lets you rearrange the listed rules.

#### Pattern Tab (Token Dialog Box) {#pattern-tab-token-dialog-box .heading4}

The pattern token can take the values that match to a single regular
expression (that is, pattern).  The syntax of the regular expression
used by the utility is described in the "Regular Expressions for the
Utility and Parsing System" topic.  The token is defined by specifying
the regular expression and the standardization rules.  The
standardization rules are defined in the same manner as for the
characters token type.

![](o121541.png){#f121541 .hgdalloutputslinkedgeomediatemplate
height="445" width="422" vspace="0" hspace="0" align="bottom"
border="0"}

**Regular expression to match**---Contains the regular expression that
defines the value of the token.  The string in this field should be a
valid regular expression. The string is shown with the current
preprocessing options applied. Character classes\' abbreviations (\\d,
\\S, and so forth - See the \"Regular Expressions for the Utility and
Parsing System\" topic for a full list.) are not affected by the
preprocessing. On clicking **OK** or the field\'s losing focus, the
preprocessing options are reapplied.

#### Replacements Tab (Token Dialog Box) {#replacements-tab-token-dialog-box-1 .heading4}

This tab is the same as for the characters token type.

#### External Rules Tab (Token Dialog Box) {#external-rules-tab-token-dialog-box .heading4}

The *external rules* token can take the values that are defined by some
other parsing rules.  Those external parsing rules also define the
standardization rules for the token.  

Using existing parsing rules allows creation of a hierarchical structure
of the parsing rules.  The token is defined by specifying the external
parsing rules file.

![](o121542.png){#f121542 .hgdalloutputslinkedgeomediatemplate
height="445" width="422" vspace="0" hspace="0" align="bottom"
border="0"}

File containing external parsing rules---Contains the location of the
referenced parsing rules file (XML).  You can type the filename
directly, or select it by clicking **Browse**. **Browse** displays the
standard Windows Open File dialog box titled **Choose External Parsing
Rules File** with the default folder being the
*\\GeocodingModels\\AddressParsingRules* folder under the parent folder
of the location of the utility executable.

**Description**---Displays the description of the external parsing
rules.

**Status**---Contains the status of the external parsing rules.  It can
be either Valid or an error message (if the referenced rules cannot be
used to initialize the parsing system).

**Edit**---Launches another instance of this utility with the specified
parsing rules file.  This makes it possible to modify the referenced
parsing rules, save changes, and then return to the design of the
current set of rules.

**Refresh**---Refreshes the information in the two previous fields.

#### Reference Tab (Token Dialog Box) {#reference-tab-token-dialog-box .heading4}

The reference token is identical to some other referenced token in the
parsing rules.  It can contain the same values, and it has the same
standardization rules.  The reference token is defined by specifying the
referenced token only.  The referenced token can be of any type but the
reference type.

![](o121543.png){#f121543 .hgdalloutputslinkedgeomediatemplate
height="446" width="424" vspace="0" hspace="0" align="bottom"
border="0"}

**Referenced token**---Contains the list of tokens defined in the active
parsing rules.  The tokens of reference type and the token being edited
are not listed in this drop-down list.

### Training Data Tab {#training-data-tab .heading3}

This tab displays all the training samples defined in the active parsing
rules.  A training sample is a sample text and a sequence of tokens that
is supposed to be recognized by the parsing system in this sample text.
 For each training sample, its token sequence, sample text, weight, and
status are shown.  You can add more training samples, as well as modify,
delete, or rearrange the existing ones on this tab.

![](o121544.png){#f121544 .hgdalloutputslinkedgeomediatemplate
height="600" width="600" vspace="0" hspace="0" align="bottom"
border="0"}

Every training sample has a weight that represents how often such a
token sequence is expected to appear in real input strings (that is,
addresses).  The weight is a positive integer.  The greater the weight,
the more common this sequence is in real life.

Actually, only the sequence of tokens and the weight of the sample are
used to train the parsing system.  They are used to calculate
probabilities of a token following another one, being the first in the
sequence and being the last in the sequence.  Changing any sequence of
tokens or its weight results in a different set of probabilities, which
can result in different parsing results for some input strings.  The
sample text is an optional example realizing the token sequence.  It is
a sample demonstrating a case in which the token sequence can be
observed.  If present, it is also used by the utility to validate the
training results.

**Token Sequence**---Displays the order of the tokens in the training
sample.  Every training sample has at least one token in the token
sequence.

**Sample Text**---Displays a string that forms that token sequence.  If
present, it is used to compute the status of the training sample, but it
can also be empty.

**Weight**---Displays the weight of the training sequence.

**Status**---Displays the status of the training sequence.  It is
calculated for every training sample that has a non-empty sample text in
the following way:

The system is initialized by the active parsing rules.  The sample text
is parsed by the system, and the utility verifies whether the parsed
token sequence and the token values are the same as specified in the
training sample.  If they differ, the status of the training sample is
set to Failed.

**Selected token sequence with associated values**---Displays the token
sequence along with token values of the currently selected training
sample.

**Add**---Lets you add a new training sample.  You click this button to
display the blank **Training Sample** dialog box on which you can enter
all the parameters for the new training sample.  The new training sample
is added to the end of the list.

**Properties**---Lets you edit an existing training sample.  You first
select the appropriate sample in the list; then click the button or
press the F2.  This displays the **Training Sample** dialog box
populated with selected training sample parameters, which you can change
as needed.

**Delete**---Lets you delete a training sample.  You select the
appropriate sample in the list; then click this button or press DELETE.
 You are prompted for confirmation to prevent accidental deletion.

**Move Up**/**Down**---Lets you reorder the training samples within the
list.  The order is not important.

**Show only failed results**---When checked, filters the list of
displayed training samples so that only samples having a Failed status
are shown in the list.

**Show only sequences with**---When checked and a token name is selected
in its drop-down list, filters the list of displayed training samples so
that only samples are displayed that contain the selected token in their
token sequence.

You can use these two filters simultaneously.  The following example
shows the training data for the parsing rules filtered by the 'STR_TYPE'
token:

![](o121545.png){#f121545 .hgdalloutputslinkedgeomediatemplate
height="600" width="600" vspace="0" hspace="0" align="bottom"
border="0"}

### Training Sample Dialog Box {#training-sample-dialog-box .heading3}

You use this dialog box for creating and changing training samples.  It
defines a token sequence along with optional sample text.

![](o121546.png){#f121546 .hgdalloutputslinkedgeomediatemplate
height="307" width="587" vspace="0" hspace="0" align="bottom"
border="0"}

**Sample text**---Contains the sample text that represents one example
of the token sequence of the training sample. Initially the text is
shown with the preprocessing options applied.  Pressing ENTER while
input focus is on this field has the same effect as pressing **Parse**.
Before parsing or if the focus is shifted from the field, the text is
processed according to the preprocessing options, and the content of the
field is replaced with the modified text.

**Weight**---Contains the weight of the token training sample.

**Parse**---Re-initializes the parsing system, taking into account the
changes made in this dialog box (that is, with the token sequence and
weight specified in the dialog box), re-parses the text in the **Sample
text** field, and fills the **Parsed token sequence** list with the
parser output.  This button is enabled only if the **Sample text** field
contains a non-empty string, and only if sample text, weight, or
training token sequence is changed.

**Available tokens**---Contains all tokens defined in the active parsing
rules.

**Training token sequence**---Contains the token sequence.  It can be
changed in the following ways:

- The **Replace Training Sequence** button under the **Parsed token
  sequence** list replaces the current training sequence with the parsed
  sequence.
- The arrow button to the left of the **Parsed token sequence** list
  inserts the selected token with its value in the **Parsed token
  sequence** list above the selected token in the **Training token
  sequence** list.
- The arrow button to the left of the **Training token sequence** list
  inserts the selected token in the **Available tokens** list above the
  selected token in the **Training token sequence** list.  The token
  receives the empty (that is, undefined) value.

The first button under the **Training token sequence** list displays the
**Token Value** dialog box, which lets you edit the selected **Token**
and its **Value**. The value is shown with the current preprocessing
options applied. On clicking **OK** button or the field\'s losing focus,
the preprocessing options are reapplied.

![](o121547.png){#f121547 .hgdalloutputslinkedgeomediatemplate
height="132" width="366" vspace="0" hspace="0" align="bottom"
border="0"}

**Parsed token sequence**---Contains the sequence of the token names and
their values as a result of parsing the sample text.

**Delete**---Lets you delete the selected token from the **Training
token sequence** list.  You select the appropriate sample in the list;
then click this button or press DELETE.

**Move Up**/**Down**---Lets you reorder the tokens within the Training
token sequence list.

### Output Tab {#output-tab .heading3}

This tab displays all *output entities* defined in the active parsing
rules.  The output entities define how the parsing result is presented
to you.  For each output entity, its required tokens and contents of its
output elements are shown.  You can add, edit, delete, or rearrange
output entities on this tab.

![](o121548.png){#f121548 .hgdalloutputslinkedgeomediatemplate
height="600" width="600" vspace="0" hspace="0" align="bottom"
border="0"}

Output entities define how the parsed strings are returned to the user.
 An output entity consists of output elements.  Output entities are
introduced because returning all tokens along with the associated values
is often inconvenient for the user because the number of tokens can be
very large.  Many tokens are introduced to increase the quality of
parsing/standardization and make little sense to the user of the parsing
system.

Consider the example of US numbered route names:  INTERSTATE, US HWY,
COUNTY ROAD, OLD US HIGHWAY, ALABAMA ROUTE, NATIONAL FOREST ROAD, and so
forth.  At least the following tokens are used in the sample parsing
rules for US street names delivered with the utility:

- Route type (Interstate, Highway, Road, and so forth)
- Route 'owner' type (COUNTY in 'COUNTY ROAD', 'ALABAMA COUNTY ROUTE')
- Route 'owner' name (ALABAMA in 'ALABAMA COUNTY ROUTE', 'ALABAMA HWY')
- Route pre-modifier (banner) as \'OLD\' in \'OLD US HWY\'

To obtain the final route name, the values of all four (and potentially
more) tokens should be concatenated.

Thus, the parsing rules designer can group some token values so that
their content is returned as a single element to the user.  The element
value is obtained by concatenating the specified token values in a given
order.  For example, no matter how many tokens are used to recognize
street type in the US street names, all these tokens can be grouped
(that is, the values of these tokens concatenated) so that the street
type is returned as a single string.

The tokens of *external rules* type can take long string values, for
example, the whole US street name.  To preserve the information about
the string recognized and parsed with the *external rules* token, the
output elements of that token are used instead of a single token value
in construction of the *parsing rules* output elements.  The sample
parsing rules for US street names delivered with the utility produce a
single output entity with five output elements that can be referred as
*street pre-direction*, *street pre- type*, *street name*, *street
type*, and *street post- direction*.  The US post addresses parsing
rules reference to the parsing rules for US street names by defining the
*external rules* token named STREET.  In the construction of the output
elements, the street name is referred as STREET\[1\]\[3\] (that is, the
third element of the first output entity of the external rules token),
street type as STREET\[1\]\[4\], and so forth.

**Add**---Lets you add a new output entity.  You first click this button
or press INSERT while input focus is on the list to display the blank
**Output Entity** dialog box on which you can enter all the parameters
for the new output entity.  The new output entity is then added to the
end of the list.

**Properties**---Lets you edit an output entity.  You first select the
appropriate entity in the list; then click this button or press ENTER.
 This displays the **Output Entity** dialog box populated with selected
output entity parameters, which you can change as needed.

**Delete**---Lets you delete an output entity.  You select the
appropriate entity in the list; then click this button or press DELETE.
 You are prompted for confirmation to prevent accidental deletion.

**Move Up**/**Down**---Lets you reorder the output entities within the
list.  The order is not essential for parsing, but it is essential for
the user.

#### Output Entity Dialog Box {#output-entity-dialog-box .heading4}

You use this dialog box to define a new output entity or to modify an
existing one.  It contains two tabs, **Required Tokens** and **Output
Elements**.

![](o121549.png){#f121549 .hgdalloutputslinkedgeomediatemplate
height="445" width="422" vspace="0" hspace="0" align="bottom"
border="0"}

**Required Tokens Tab (Output Entity Dialog Box)**

**At least one of the checked token must be present in this
entity**---Contains the set of required tokens for a given output entity
that you can change.  If the sequence of tokens produced by parsing a
string contains at least one of the required tokens, this entity is
output by the parsing system.  Any token can be added to the set of
required tokens by checking the corresponding check box.

The tokens of the *external rules* type can output more than one record.
 The tab lists the names of such tokens suffixed with the entity index
in the square brackets.  For example, if three output entities are
defined for the external rules token named STREET, STREET\[1\],
STREET\[2\], and STREET\[3\], the items are present in the list.  It is
a short notation for all required tokens of the corresponding output
entity of the STREET token. At least one of the tokens must be marked as
required.

**Output Elements Tab (Output Entity Dialog Box)**

The tab displays and allows changes to the selected output entity
elements.

![](o121550.png){#f121550 .hgdalloutputslinkedgeomediatemplate
height="445" width="422" vspace="0" hspace="0" align="bottom"
border="0"}

**Element Format**---Contains the output entity elements.

**Add**---Lets you add a new output element.  You first click this
button, press INSERT while input focus is on the list, double click the
uppermost empty row in the list, or press ENTER while focus is on that
row to display the blank **Output Element** dialog box on which you can
define the new output element.  The new output element is then added
above the currently selected one.

**Properties**---Lets you edit an output element.  You first select the
appropriate element in the list and then double click on it, click this
button, or press ENTER.  This displays the **Output Element** dialog box
populated with the current output element parameters, which you can
change as needed.

**Delete**---Lets you delete an output element.  You select the
appropriate element in the list; then click this button or press DELETE.

**Move Up**/**Down**---Lets you reorder the output elements within the
list.  The order is not essential for parsing but is essential for the
user.

#### Output Element Dialog Box {#output-element-dialog-box .heading4}

You use this dialog box to define the structure of an output element.

![](o121551.png){#f121551 .hgdalloutputslinkedgeomediatemplate
height="328" width="518" vspace="0" hspace="0" align="bottom"
border="0"}

**Available tokens**---Contains all tokens defined in the active parsing
rules.  The token values are used as is for all token types but the
external rules type.  The tokens of this type itself define output
entity(s) and element(s).  Instead of using the whole token value, its
output elements are used in construction of the current element value.
 For this, tokens of the external rules type must be suffixed with its
entity index and element index.  To add a token to the **Element
format** field, select its name and double click on it or press the down
arrow button under the list.  The token is inserted into the field at
the cursor position.

**Predefined token separators**---Contains the most frequently used
token separators.  To insert the token separator into the **Element
format** field, select the separator in the list and double click on it,
or press the down arrow button under the list.  The separator is
inserted in the field at the cursor position.

**Element format**---Contains the sequence of tokens and separator
strings.  The element value is obtained by concatenating the specified
token values in a given order.  If the token value is not empty, the
string specified immediately before the token is added to the result
first.  You can also type directly into this field.

The string in this field should comply with the following restrictions:

- It should contain only token names and token separators.
- It should start and end with the token name.

The tokens of the external rules type should be suffixed with its output
entity index and element index in square brackets.

- Token separators are strings enclosed in quotes.  If the string itself
  contains the quotes, they should be doubled.
- Only one token separator is allowed between neighboring token names.

### Description Tab {#description-tab .heading3}

This tab contains a single field that displays a description of the
active parsing rules.  It is a way for the rules designer to provide
some documentation on the rules being created.

![](o121552.png){#f121552 .hgdalloutputslinkedgeomediatemplate
height="600" width="600" vspace="0" hspace="0" align="bottom"
border="0"}

### Testing Data Tab {#testing-data-tab .heading3}

The tab lets you test the active parsing rules on a large amount of
data.  It contains two subtabs, **Test Parameters** and **Test
Results**.

![](o121553.png){#f121553 .hgdalloutputslinkedgeomediatemplate
height="600" width="600" vspace="0" hspace="0" align="bottom"
border="0"}

#### Test Parameters Tab (Testing Data Tab) {#test-parameters-tab-testing-data-tab .heading4}

This tab defines the data source and displays the progress of the
testing.

**Data Source**---Defines where to read the test addresses from.  It can
be either a text file or a database.

**File**---When this option is selected, the addresses are read from the
text file.  The specified file should contain one string to be parsed
per line.  It can be either in any of the Unicode encodings (utf-7,
utf-8, or utf-16) or in local code page encoding.  The Unicode files are
detected by the presence of Byte-Order Mask (BOM) in the beginning of
the file.  It is possible to type the filename in the field or to select
it through **Browse**.

**GeoMedia warehouse**---When this option is selected, the addresses are
read from the GeoMedia warehouse.  Press **Connect** to establish a
warehouse connection.  This displays the standard **GeoMedia New
Connection** dialog box, which lets you make a warehouse connection.

**ADO database**---When this option is selected, the addresses are read
from the ADO database. Press **Connect** to establish connection to the
database through the **Data Link Properties** dialog box.  You should
select the connection type and then, after clicking **Next**, you
specify the connection parameters.  The parameters of the established
connection are written in the field as a single string.

![](o121554.png){#f121554 .hgdalloutputslinkedgeomediatemplate
height="460" width="367" vspace="0" hspace="0" align="bottom"
border="0"}

**Source table**, **Source column**, and **Filter** on the **Test
Parameters** tab are enabled after establishing the connection. The
**Source table** contains the names of all tables in the database.  The
**Source column** contains all field names in the selected table in
alphabetical order.  The **Filter** can be used to limit the number of
test strings by providing a valid SQL where clause, for example, 'where
len(StreetName) \> 15'.

**Report**---Displays the following information during testing: **Total
records**, **Processed records**, **Parsed**, **Unparsed**, **Time
elapsed**, **Time left (estimated)**, and **Records per second**.

If the addresses are taken from the database, only different records are
processed.  Because of this, the number of processed records after the
test can be much less than a user expects to see.  This is also a reason
for possibly having a long delay between pressing **Run** and real
address testing and beginning of statistic update.

![](o121555.png){#f121555 .hgdalloutputslinkedgeomediatemplate
height="602" width="610" vspace="0" hspace="0" align="bottom"
border="0"}

**Run**---Starts the test.  Currently defined preprocessing options are
applied to all addresses before parsing. This button is enabled only if
the status of the active parsing rules is  **Valid**.  All source data
parameters should be correctly set:

- If the addresses are to be read from the file, it must exist.
- If the addresses are to be read from the GeoMedia warehouse or a
  database, the source table and source field combo boxes should not be
  empty.

During testing the parsing rules cannot be modified, and all other
panels of the utility are disabled.

**Run i**s replaced with **Stop** during processing; pressing it
interrupts the testing process.

#### Test Results Tab (Testing Data Tab) {#test-results-tab-testing-data-tab .heading4}

If the test has completed or is interrupted, all the tabs of the utility
are enabled, and the **Test Results** tab becomes the active tab.

![](o121556.png){#f121556 .hgdalloutputslinkedgeomediatemplate
height="600" width="600" vspace="0" hspace="0" align="bottom"
border="0"}

**Token sequences**---Displays the different token sequences in the
**Token sequence** column and a count of the number of each that were
encountered during parsing in the **Number of Strings** column.

**Strings yielding the sequence (**\<number\>**)**---Contains all the
strings that on parsing produce the selected token sequence. For every
string the token values are shown.

**Perform standardization**---Turns on and off the standardization in
the **Output fields** grid.

**Output fields**---Contains the output records of the selected string.
 This is how the system will return the parsed address.

**Save As**---Displays the **Save Test Results** dialog box that lets
you save all results to a set of CSV files.

**Save Test Results Dialog Box**

![](o121557.png){#f121557 .hgdalloutputslinkedgeomediatemplate
height="218" width="453" vspace="0" hspace="0" align="bottom"
border="0"}

**Output folder**---Contains the name of the folder in which to save the
results.  You can type its name or select it through **Browse**.  The
default folder for the subdialog box is the GeoMedia *\\Warehouses*
folder.

For every token sequence presented in the **Token sequences** list on
the **Test Results** tab, a CSV file is generated.  All unparsed input
strings are saved to the file named *\_\_unparsed.csv*, which can be
empty.  The information about all other token sequences is written to
the files named *001.csv*, *002.csv*, and so forth.  Every such file
contains the following:

- The header line (comma-separated column headers of the **Strings
  yielding the sequence** list).
- Separator line (80 dashes).
- The contents of the **Strings yielding the sequence** list, which is
  saved one row per line with the items comma-separated.

A special index file named *\_\_index.csv* is also generated.  It
contains the short test report (number of processed records and the
elapsed time) and the list of all generated files (*\_\_unparsed.csv*,
*001.csv*, *002.csv*, and so forth).  Besides filename, the list also
contains the number of input strings that yield the corresponding token
sequence and the token sequence itself.

All files are saved in utf-8 encoding with byte-order mark (BOM).

**Output Options**

**Remove all previously generated files**---When checked, removes all
CSV files previously generated by this utility that are located in the
output folder.

**Write token names**---Affects the content of the output CSV files.  If
checked, the generated CSV files contain not only the token values but
also the token names.

**Save**---Saves the result of testing to the specified output folder.
 When saving, this button changes to **Stop**, **Cancel** is disabled,
and the progress is displayed.  If the testing results are saved
successfully, the dialog box closes.  If you interrupt the process, you
are asked for a confirmation to stop.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Overview of the Define Parsing Rules                                 |
| Utility](121512.htm){target="_self"}                                  |
|                                                                       |
| [Parsing Address Data](parsing_address_data.htm){target="_self"}      |
|                                                                       |
| [Defining Parsing Rules                                               |
| Utility](defining_parsing_rules.htm){target="_self"}                  |
|                                                                       |
| [Looking at the Utility User                                          |
| Interface](looking_at_the_utility_user_interface.htm){target="_self"} |
|                                                                       |
| [Regular Expressions for the Utility and Parsing                      |
| System](regular_expressions_used.htm){target="_self"}                 |
|                                                                       |
| [Predefined Sets of Characters Used on the Characters Panel, Token    |
| Dialog Box](215730.htm){target="_self"}                               |
|                                                                       |
| [About Hexagon](573725_6.htm){target="_self"}                         |
|                                                                       |
| [Product Documentation Copyright and Terms of                         |
| Use](759985_5.htm){target="_self"}                                    |
+-----------------------------------------------------------------------+
