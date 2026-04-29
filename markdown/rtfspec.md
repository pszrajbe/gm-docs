#### Rich Text Format (RTF) Specification {#t121466 .heading4}

**Font pitch**

The control word, denoted as \\fprqN, specifies if the font is Fixed or
Variable. If the font pitch is Fixed, every character has the same
width. If the font pitch is Variable some letters are wider than others
(that is, the letter \"i\" is not as wide as the letter \"W\"). Values
for N are 0 (default pitch), 1(fixed pitch) and 2 (variable pitch).

**Font family**

RTF supports font families so that applications can attempt to
intelligently choose fonts if the exact font is not present on the
reading system. RTF uses the following control words to describe the
various font families.

  ------------------ ----------------------------------------------- --------------------------------
  **Control word**   **Font family**                                 **Examples**
  \\fnil             Unknown or default fonts (the default)          Not applicable
  \\froman           Roman, proportionally spaced serif fonts        Times New Roman, Palatino
  \\fswiss           Swiss, proportionally spaced sans serif fonts   Arial
  \\fmodern          Fixed-pitch serif and sans serif fonts          Courier New, Pica
  \\fscript          Script fonts                                    Cursive
  \\fdecor           Decorative fonts                                Old English, ITC Zapf Chancery
  \\ftech            Technical, symbol, and mathematical fonts       Symbol
  \\fbidi            Arabic, Hebrew, or other bidirectional font     Miriam
  ------------------ ----------------------------------------------- --------------------------------

**Charset**

The control word, denoted as \\fcharsetN, specifies the character set of
a font in the font table. Values for N are defined by Windows header
files, as follows:

  ----- --------------------
  0     ANSI
  1     Default
  2     Symbol
  3     Invalid
  77    Mac
  128   Shift Jis
  129   Hangul
  130   Johab
  134   GB2312
  136   Big5
  161   Greek
  162   Turkish
  163   Vietnamese
  177   Hebrew
  178   Arabic
  179   Arabic Traditional
  180   Arabic user
  181   Hebrew user
  186   Baltic
  204   Russian
  222   Thai
  238   Eastern European
  254   PC 437
  255   OEM
  ----- --------------------

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Appendix](121470.htm){target="_self"}                                |
|                                                                       |
| [CAD Server Schema](cadserverschema.htm){target="_self"}              |
|                                                                       |
| [AutoCAD Scanner](autocadscanner.htm){target="_self"}                 |
|                                                                       |
| [IGDS Scanner](igdsscanner.htm){target="_self"}                       |
|                                                                       |
| [MicroStation Version 8                                               |
| Scanner](microstationversion8scanner.htm){target="_self"}             |
|                                                                       |
| [Error Handling](errorhandling.htm){target="_self"}                   |
+-----------------------------------------------------------------------+
