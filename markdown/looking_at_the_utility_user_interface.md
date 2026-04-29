### Looking at the Utility User Interface {#t121518 .heading3}

The **Define Parsing Rules Utility** dialog box contains three menus and
five tabs, which in turn contain subtabs.

![](o121519.png){#f121519 .hgdalloutputslinkedgeomediatemplate
height="600" width="600" vspace="0" hspace="0" align="bottom"
border="0"}

The status bar at the bottom of the dialog box contains two sections.
 The first shows command tooltips.  The second contains a parsing rules
status indicator that shows the current state of the active parsing
rules (that is, the parsing rules being edited).  If the parsing system
can be successfully initialized with them, the indicator displays
**Valid** on a green background.  If the active parsing rules contain at
least one error, the indicator displays **Not Valid** on a red
background.  In this case, more detailed information is available by
double- clicking the indicator or by running the **Rules \> View
Errors** command.  The status of the rules is constantly monitored, and
the indicator is updated with every change.

### Define Parsing Rules Utility Menus {#define-parsing-rules-utility-menus .heading3}

The **Define Parsing Rules Utility** dialog box contains three menus,
**File**, **Rules**, and **Help**.

#### File Menu {#file-menu .heading4}

The **File** menu commands let you create and manipulate parsing rules
files.

![](o121520.png){#f121520 .hgdalloutputslinkedgeomediatemplate
height="181" width="203" vspace="0" hspace="0" align="bottom"
border="0"}

**New**---Creates empty parsing rules.  If active parsing rules have not
been saved since the last change, you are prompted to save them before
creating parsing rules.

**Open**---Opens a parsing rules file (XML).  It displays the standard
Windows file open dialog box titled **Open Parsing Rules** with the
default folder \\GeocodingModels\\AddressParsingRules under the parent
folder of the location of the utility executable.

If you select a parsing rules file that is already opened in the
utility, you are asked for a confirmation to reload active parsing rules
from disk.  If the active parsing rules have not been saved since the
last change, you are prompted to save them before opening the other
parsing rules file just as with the **New** command.

**Save**---Saves active parsing rules.  If the active parsing rules have
not been saved before, or if the active parsing rules file were loaded
from a read-only file, the command works just as with the Save As
command.  The parsing rules are stored in an XML file that conforms to
the Parsing Rules XML Schema.  The file is always saved in utf-8
encoding.

If the preprocessing options were customized with the **Preprocessing
Options** command and differ from the default, the utility creates a
Version 1.1 parsing rules XML file. If preprocessing options were not
customized, or were reset to default, the utility creates a Version 1.0
parsing rules XML file.

**Save As**---Saves active parsing rules to a different file (XML)
through the standard Windows Save As dialog box titled **Save Parsing
Rules As**.

If the active parsing rules have not been saved before, the default
folder is the \\GeocodingModels\\AddressParsingRules folder under the
parent folder of the location of the utility executable, and the default
filename is Untitled.xml.  Otherwise, the active parsing rules filename
is used as default for the default folder and the default filename.

*Most Recently Used File List*---Contains at most the ten most recently
used parsing rules filenames.

**Exit**---Exits the utility.  If you have made any changes to the
active parsing rules since the last time they were saved, you are
prompted to save them to a file just as with the **New** command.

#### Rules Menu {#rules-menu .heading4}

The **Rules** menu commands let you define preprocessing options used by
the utility, test parsing rules, and review parsing rules errors.

![MenuRulesPNG New](o218831.png){#f882852
.hgdalloutputslinkedgeomediatemplate height="133" width="202" vspace="0"
hspace="0" align="bottom" border="0"}

**Preprocessing Options**---Displays the **Preprocessing Options**
dialog box that lets you change preprocessing options for input strings.

![PreprocessingOptions New](o218838.png){#f882854
.hgdalloutputslinkedgeomediatemplate height="426" width="330" vspace="0"
hspace="0" align="bottom" border="0"}

When parsing rules are used in geocoding, all strings to be parsed are
preprocessed with the combination of the transformations listed in the
geocoding model. It is natural to apply the same preprocessing options
here, while designing the parsing rules.

When a parsing rules parameter of string type is entered in a field
throughout the utility, the preprocessing options are automatically
applied to it. If the options are changed, strings previously input are
not converted with the modified preprocessing options. So it is
recommended to set the preprocessing options at the beginning of the
parsing rules creation.

Preprocessing options are stored in the parsing rules XML file. They are
used only by the utility and are ignored by the parsing object. If
parsing rules are used from a geocoding model, the parsing object uses
preprocessing options defined in the geocoding model.

**Case conversion**---Defines a case conversion rule. It applies only to
characters from Roman, Greek, Cyrillic, and Armenian alphabets. The
available values are: **None**, **To upper** (the default), and **To
lower**.

**Chinese script conversion**---Two standard sets of contemporary
Chinese written language are traditional and simplified Chinese
characters. Most Chinese characters have only traditional form, while a
smaller part have both forms. The drop-down list defines the conversion
rule for Chinese characters. The available values are: **None** (the
default), **To traditional**, and **To simplified**.

**Japanese script conversion**---The modern syllabic Japanese scripts
are hiragana and katakana. There is one-to-one correspondence between
the syllables in the scripts. The drop-down list defines the conversion
rule for Japanese syllables. The available values are: **None** (the
default), **To** **hiragana**, and **To katakana**.

**Full/half-width characters**---In CJK (Chinese-Japanese-Korean)
computing, graphic characters are traditionally classed into fullwidth
and halfwidth characters. Characters having both half-width and
full-width forms are the ones located in the 'Halfwidth and Fullwidth
Forms' Unicode block U+FF00--FFEF and their ordinary counterparts. The
drop-down list defines the character width conversion rule. The
available values are: **None** (the default), **To full width**, and
**To half width**.

**Accented characters conversion**---The accented characters in Unicode
can be encoded in two ways, as a single character (=precomposed), say à
(U+00E0), or as a main character and a combining diacritical mark
(=composite), say a (U+0061) + combining grave accent (U+0300). The
drop-down list defines the accented character conversion rule. The
available values are: **None** (the default), **To** **composite**, and
**To precomposed**.

**Fold compatibility zone characters**---The compatibility zone in
Unicode consists of characters in the range 0xF900 through 0xFFEF that
are assigned to characters from other character-encoding standards but
are actually variants of characters that are already in Unicode. The
compatibility zone is used to support round-trip mapping to these
standards. If this check box is checked, all characters from the
compatibility zone are replaced with their original form. By default
this checkbox is unchecked.

**Fold digits**---There are a number of ways to represent a digit in
Unicode. For example, digit 6 can also be presented as fullwidth form 6,
Devanagari digit ?, Bengali digit ?, and so forth. If this check box is
checked, all such digits are replaced with their standard equivalents,
that is, Unicode characters 0 through 9. By default this check box is
unchecked.

**Expand ligatures**---Some characters, called ligatures, combine
multiple letters, for example: æ, œ, ß, or ?. If this check box is
checked, every ligature is replaced with the corresponding two or more
letters: æ -\> ae, ? -\> ffi. By default this check box is unchecked.

**Convert blanks to spaces**---Besides ordinary space characters U+0020,
Unicode contains a few other characters that can be used to separate
words. They are the conventional tab, line feed, carriage return, form
feed, and other characters often characterized as *white space*, as well
as additional spaces from various code pages such as non-break space
(U+00a0), Mongolian vowel separator (U+180e), ideographic space
(U+3000), Ogham space mark(U+1680) and more. If this check box is
checked, every such 'blank' character is replaced with standard ASCII
space U+0020. By default this check box is checked.

**Remove multiple spaces**---If this check box is checked, the
consecutive space characters U+0020 are replaced with a single one. By
default this check box is checked.

The preprocessing actions are applied to an input string as shown on the
dialog box from top-to-bottom order, except that the **Expand
ligatures** action (if the corresponding check box is checked) is
performed first.

**Reset Defaults**---Resets the values in all controls in the dialog box
to their default values.

**Test Parsing Rules**---Displays the **Test Parsing Rules** dialog box
that lets you test the active parsing rules.  This command does not make
any changes to the active parsing rules.  You can use this command only
if the status of the parsing rules is **Valid**.

![](o121522.png){#f121522 .hgdalloutputslinkedgeomediatemplate
height="311" width="424" vspace="0" hspace="0" align="bottom"
border="0"}

**Text to parse**---Contains the string to be parsed that you type.
 Pressing ENTER or clicking **Parse** parses the string with the active
parsing rules. Before parsing, or if the focus is shifted from the
field, the text is processed according to the preprocessing options and
the content of the field is replaced with the modified text.  If the
string is parsed successfully, the **Token sequence** and **Output
entities and elements** grids are populated with the results.
 Otherwise, the grids are cleared.

**Perform standardization**---Standardizes the parsed values when
checked.   Your selection affects the values in both the **Token
sequence** and **Output entities and elements** grids. However, changing
the setting of this check box does not affect the already parsed values
in the grids.  For the changes to take effect, you must first re-parse
the input string.

**Token sequence grid**---Contains the token names and their values that
together form the input parsed string.

**Output entities and elements grid**---Contains all the output entities
that are produced after parsing the input string.

**Close**---Closes the dialog box.  You can also press ESC.

**Refresh Status**---Refreshes the status of the active parsing rules.
 This status is constantly monitored and updated by the utility.  But
the parsing rules file is not standalone -- it can reference other
parsing rules or CSV files.  Any change to those files can change the
status of the active parsing rules that would not be reflected in the
user interface.  This command lets you manually refresh parsing rules
status in such a case.

**View Errors**---Displays a dialog box containing the error message
returned from the parsing system.  You can only use this command if the
status of the parsing rules is **Not Valid**.

![](o121523.png){#f121523 .hgdalloutputslinkedgeomediatemplate
height="251" width="308" vspace="0" hspace="0" align="bottom"
border="0"}

#### Help Menu {#help-menu .heading4}

The **Help** menu displays the *Define Parsing Rules Utility Help* file.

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
| [Define Parsing Rules Utility                                         |
| Tabs](define_parsing_rules_utility_tabs.htm){target="_self"}          |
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
