### Regular Expressions for the Utility and Parsing System {#t121558 .heading3}

The simplest regular expression (that is, regexp; or, pattern) is simply
a string of characters.  Such regular expressions match to the same
(sub)string of characters.  For example, the regular expression '37107'
matches the strings '37107', '1237107', '37107-15', and so forth, and it
does not match strings '5678', '3710', and so forth.

Not all characters can be used as is in a regular expression.  Some
characters, called metacharacters, are reserved for use in regular
expression's notation.  The metacharacters are the following:  **{ }**,
**\[ \]**, **( )**, **\^**, **\$**, **.**, **\|**, **\***, **+**, **?**,
and **\\**.

A metacharacter can be matched by putting a backslash before it, for
example, the regular expression that matches the c:\\Program Files
string is c:\\\\Program Files.

The metacharacters **\^** and **\$** denote the start and the end of the
string respectively.

### Character Classes {#character-classes .heading3}

A character class matches to a set of characters, rather than just a
single character at a particular point in a regular expression.
 Character classes are denoted by brackets **\[ \]**, with the set of
characters to be possibly matched inside.  For example, the regular
expression **\[bcr\]** at matches to bat, cat, or rat.

Character classes also have ordinary and special characters, but the
sets of ordinary and special characters inside a character class are
different from those outside a character class.  The special characters
for a character class are the following:  **-** , **\]**, \\, **\^**,
and **\$**. These characters can also be matched by putting a backslash
before them.

The special character **-** acts as a range operator within character
class, so that the unwieldy \[0123456789\] and \[abc\...xyz\] become
\[0-9\] and \[a-z\].  For example, the regular expression item\[0-9\]
matches to item0 or item9.

If the **-** character is the first or last character in a character
class, it is treated as an ordinary character.

The special character **\^** in the first position of a character class
denotes a negated character class, which matches any character but those
in the brackets.  For example, the regular expression \[\^abc\]at does
not match aat, cat, or at, but matches all other dat, rat, 0at, %at, and
so forth.

There are several abbreviations for common character classes:

  ------------------------------ -----------------------------------------------------------------------------------------------------------
  Character class abbreviation   Meaning
  \\d                            Digit \[0-9\]
  \\D                            Not a digit \[\^0-9\]
  \\s                            Whitespace \[ \\t\\r\\n\\f\]
  \\S                            Non-whitespace character
  \\w                            Word character (alphanumeric or underscore) \[0-9a-zA-Z\_\]
  \\W                            The negated \\w: non-word character.
   \\b                           Word anchor.  It matches a boundary between a word character and a non-word character:  \\w\\W or \\W\\w.
  .                              Any character
  ------------------------------ -----------------------------------------------------------------------------------------------------------

The \\d\\s\\w\\D\\S\\W abbreviations can be used both inside and outside
of character classes.  The \\b abbreviation can be used only outside the
character class.

### Alternative Matching {#alternative-matching .heading3}

The alternation metacharacter **\|** allows matching different character
strings.  For example, the regular expression ST\|ND\|RD\|TH matches
strings ST, ND, RD, and TH and does not match all other strings.

### Grouping {#grouping .heading3}

The grouping metacharacters **( )** allow a part of a regular expression
to be treated as a single unit.  For example, the regular expression
\\d(ST\|ND\|RD\|TH\|) matches to a digit followed by ST, ND, RD, or TH
characters or simply a digit.

The grouping metacharacters **( )** also allow the extraction of the
parts of a string that matched.  For each grouping, the part that
matched inside goes into the special variables \$1, \$2, and so forth.
 They can be used in the standardization rules.  If the groupings in a
regular expression are nested, \$1 gets the group with the leftmost
opening parenthesis, \$2 the next opening parenthesis, and so forth.

### Matching Repetitions {#matching-repetitions .heading3}

The quantifier metacharacters **?**, **\***, **+**, **{**, and **}**
allow you to determine the number of repeats of a portion of a regular
expression that is considered to be a match.  Quantifiers are put
immediately after the character, character class, or grouping.  They
have the following meanings:

  -------- -----------------------------------------------------------
  A?       Match \'A\' 1 or 0 times
  A\*      Match \'A\' 0 or more times, that is, any number of times
  A+       Match \'A\' 1 or more times, that is, at least once
  A{n,m}   Match 'A' at least n times, but not more than m times
  A{n,}    Match 'A' at least n or more times
  A{n}     Match 'A' exactly n times
  -------- -----------------------------------------------------------

For example, the regular expression '\\d{5}' matches to exactly 5
digits.  It can be used to extract the US ZIP code.  The regular
expression '\\d{3}-\\d{2}-\\d{2}' can be used to match the phone number
as, for example, 123-56-89.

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
| [Define Parsing Rules Utility                                         |
| Tabs](define_parsing_rules_utility_tabs.htm){target="_self"}          |
|                                                                       |
| [Predefined Sets of Characters Used on the Characters Panel, Token    |
| Dialog Box](215730.htm){target="_self"}                               |
|                                                                       |
| [About Hexagon](573725_6.htm){target="_self"}                         |
|                                                                       |
| [Product Documentation Copyright and Terms of                         |
| Use](759985_5.htm){target="_self"}                                    |
+-----------------------------------------------------------------------+
