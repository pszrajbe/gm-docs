###### TEXT {#t183026 .heading6}

[TEXT
Example](http://community.hexagongeospatial.com/t5/Shared-Samples/TEXT-Example-Functional-Attributes/ta-p/14978){.jumptonewwindow
target="_blank"}

[Constants used in Text
Functions](dp_constants_text.htm "Constants used in Text Functions"){#h182981
.jumptemplate target="_self"}

### Description {#description .heading3}

**TEXT** formats the numeric value given by *Value* using the format
string given by *Format_text*.

### Syntax {#syntax .heading3}

TEXT(Value, Format_text)

### Elements {#elements .heading3}

**Value**

**I/O**: Input **R/O**: Required **DataType**:

**Description**: A numeric value, *gdbCurrency*, *gdbDate*, or a formula
that evaluates to a numeric value, *gdbCurrency*, or *gdbDate* data
type.

**Format_text**

**I/O**: Input **R/O**: Required **DataType**: *gdbText* or *gdbMemo*

**Description:** A formatting string.

### Return Type {#return-type .heading3}

*gdbText* or *gdbMemo*, matching the type of the second parameter.

### Remarks {#remarks .heading3}

The following format specifiers are supported in the format string for
numeric and *gdbCurrency* data types:

  ----------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Specifier   Represents
  0           Digit place holder. If the value being formatted has a digit in the position where the \'0\' appears in the format string, then that digit is copied to the output string. Otherwise, a \'0\' is stored in that position in the output string.
  \#          Digit placeholder. If the value being formatted has a digit in the position where the \'#\' appears in the format string, then that digit is copied to the output string. Otherwise, nothing is stored in that position in the output string.
  .           Decimal point. The first \'.\' character in the format string determines the location of the decimal separator in the formatted value; any additional \'.\' characters are ignored. The actual character used as a the decimal separator is specified in the Number Format of the International section in the Windows Control Panel.
  ,           Thousand separator. If the format string contains one or more \',\' characters, the output will have thousand separators inserted between each group of three digits to the left of the decimal point. The placement and number of \',\' characters in the format string does not affect the output, except to indicate that thousand separators are wanted. The actual character used as a the thousand separator in the output is specified in the Number Format of the International section in the Windows Control Panel.
  E+          Scientific notation. If any of the strings \'E+\', \'E-\', \'e+\', or \'e-\' are contained in the format string, the number is formatted using scientific notation. A group of up to four \'0\' characters can immediately follow the \'E+\', \'E-\', \'e+\', or \'e-\' to determine the minimum number of digits in the exponent. The \'E+\' and \'e+\' formats cause a plus sign to be output for positive exponents and a minus sign to be output for negative exponents. The \'E-\' and \'e-\' formats output a sign character only for negative exponents.
  'xx'/"xx"   Characters enclosed in single or double quotes are output as-is, and do not affect formatting.
  ;           Separates sections for positive, negative, and zero numbers in the format string.
  ----------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

The locations of the leftmost \'0\' before the decimal point in the
format string and the rightmost \'0\' after the decimal point in the
format string determine the range of digits that are always present in
the output string.

The number being formatted is always rounded to as many decimal places
as there are digit placeholders (\'0\' or \'#\') to the right of the
decimal point. If the format string contains no decimal point, the value
being formatted is rounded to the nearest whole number.

If the number being formatted has more digits to the left of the decimal
separator than there are digit placeholders to the left of the \'.\'
character in the format string, the extra digits are output before the
first digit placeholder.

To allow different formats for positive, negative, and zero values, the
format string can contain between one and three sections separated by
semicolons.

One section: The format string applies to all values.

Two sections: The first section applies to positive values and zeros,
and the second section applies to negative values.

Three sections: The first section applies to positive values, the second
section applies to negative values, and the third applies to zeros.

If the section for negative values or the section for zero values is
empty, that is, if there is nothing between the semicolons that delimits
the section, the section for positive values is used instead.

If the section for positive values is empty, or if the entire format
string is empty, the value is formatted using "General Number" format.
General Number formatting is also used if the value has more than 18
digits to the left of the decimal point and the format string does not
specify scientific notation.

The following format specifiers are supported in the format string for
the *gdbDate* data type:

  ----------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Specifier   Represents
  c           Displays the date using the format given by the Short date format, followed by the time using the format given by the Long time format. The actual Short date format and Long time format in the output is specified in the Date/Time Format of the International section in the Windows Control Panel.
  d           Displays the day as a number without a leading zero (1-31).
  dd          Displays the day as a number with a leading zero (01-31).
  ddd         Displays the day as an abbreviation (Sun- Sat) using the strings given by the Short date format. The actual Short date format in the output is specified in the Date/Time Format of the International section in the Windows Control Panel.
  dddd        Displays the day as a full name (Sunday- Saturday) using the strings given by the Long date format. The actual Long date format in the output is specified in the Date/Time Format of the International section in the Windows Control Panel.
  ddddd       Displays the date using the format given by the Short date format. The actual Short date format in the output is specified in the Date/Time Format of the International section in the Windows Control Panel.
  dddddd      Displays the date using the format given by the Long date format. The actual Long date format in the output is specified in the Date/Time Format of the International section in the Windows Control Panel.
  m           Displays the month as a number without a leading zero (1-12). If the m specifier immediately follows an h or hh specifier, the minute rather than the month is displayed.
  mm          Displays the month as a number with a leading zero (01-12). If the mm specifier immediately follows an h or hh specifier, the minute rather than the month is displayed.
  mmm         Displays the month as an abbreviation (Jan- Dec) using the strings given by the Short date format. The actual Short date format in the output is specified in the Date/Time Format of the International section in the Windows Control Panel.
  mmmm        Displays the month as a full name (January- December) using the strings given by the Long date format. The actual Long date format in the output is specified in the Date/Time Format of the International section in the Windows Control Panel.
  yy          Displays the year as a two-digit number (00- 99).
  yyyy        Displays the year as a four-digit number (0000-9999).
  h           Displays the hour without a leading zero (0- 23).
  hh          Displays the hour with a leading zero (00- 23).
  n           Displays the minute without a leading zero (0-59).
  nn          Displays the minute with a leading zero (00- 59).
  s           Displays the second without a leading zero (0-59).
  ss          Displays the second with a leading zero (00- 59).
  t           Displays the time using the format given by the Short time format. The actual Short time format in the output is specified in the Date/Time Format of the International section in the Windows Control Panel.
  tt          Displays the time using the format given by the Long time format. The actual Long time format in the output is specified in the Date/Time Format of the International section in the Windows Control Panel.
  am/pm       Uses the 12-hour clock for the preceding h or hh specifier, and displays \'am\' for any hour before noon, and \'pm\' for any hour after noon. The am/pm specifier can use lower, upper, or mixed case, and the result is displayed accordingly.
  a/p         Uses the 12-hour clock for the preceding h or hh specifier, and displays \'a\' for any hour before noon, and \'p\' for any hour after noon. The a/p specifier can use lower, upper, or mixed case, and the result is displayed accordingly.
  ampm        Uses the 12-hour clock for the preceding h or hh specifier, and displays the AM symbol for any hour before noon, and the PM symbol for any hour after noon. The actual AM and PM symbols in the output are specified in the Date/Time Format of the International section in the Windows Control Panel.
  /           Displays the date separator character given by the actual date separator in the Date/Time Format of the International section in the Windows Control Panel.
  :           Displays the time separator character given by the actual time separator in the Date/Time Format of the International section in the Windows Control Panel.global variable.
  'xx'/"xx"   Characters enclosed in single or double quotes are displayed as-is, and do not affect formatting.
  ----------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Format specifiers may be written in upper case as well as in lower case
letters---both produce the same result.

If the string given by the *Format_text* parameter is empty, the date
and time value is formatted as if a \'c\' format specifier had been
given.

+-------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                      |
|                                                                               |
| [Expression Function List](183114.htm){target="_self"}                        |
|                                                                               |
| [% (Modulo)](dp__modulo.htm){target="_self"}                                  |
|                                                                               |
| [& (Bitwise AND)](dp__bitwise_and.htm){target="_self"}                        |
|                                                                               |
| [\* (Multiply)](dp__multiply.htm){target="_self"}                             |
|                                                                               |
| [+ (Add)](dp__add.htm){target="_self"}                                        |
|                                                                               |
| [+ (Positive)](dp__positive.htm){target="_self"}                              |
|                                                                               |
| [- (Negative)](dp__negative.htm){target="_self"}                              |
|                                                                               |
| [- (Subtract)](dp__subtract.htm){target="_self"}                              |
|                                                                               |
| [/ (Divide)](dp__divide.htm){target="_self"}                                  |
|                                                                               |
| [\^(Bitwise Exclusive OR)](dp_bitwiseexclusiveor.htm){target="_self"}         |
|                                                                               |
| [ABS](dp_abs.htm){target="_self"}                                             |
|                                                                               |
| [ACOS](dp_acos.htm){target="_self"}                                           |
|                                                                               |
| [ALIGNMENT](dp_alignment.htm){target="_self"}                                 |
|                                                                               |
| [AND](dp_and.htm){target="_self"}                                             |
|                                                                               |
| [ANGLE](dp_angle.htm){target="_self"}                                         |
|                                                                               |
| [AREA](dp_area.htm){target="_self"}                                           |
|                                                                               |
| [Arithmetic Operators](faarithmetic_operators.htm){target="_self"}            |
|                                                                               |
| [ASIN](dp_asin.htm){target="_self"}                                           |
|                                                                               |
| [ATAN](dp_atan.htm){target="_self"}                                           |
|                                                                               |
| [ATAN2](dp_atan2.htm){target="_self"}                                         |
|                                                                               |
| [AVEDEV](dp_avedev.htm){target="_self"}                                       |
|                                                                               |
| [Average,AVG](dp_averageavg.htm){target="_self"}                              |
|                                                                               |
| [BETWEEN / NOT BETWEEN](dp_between__not_between.htm){target="_self"}          |
|                                                                               |
| [Bitwise Operators](fabitwise_operators.htm){target="_self"}                  |
|                                                                               |
| [BLUE](dp_blue.htm){target="_self"}                                           |
|                                                                               |
| [CAST](dp_cast.htm){target="_self"}                                           |
|                                                                               |
| [CEILING](dp_ceiling.htm){target="_self"}                                     |
|                                                                               |
| [CENTERPOINT](dp_centerpoint.htm){target="_self"}                             |
|                                                                               |
| [CENTROID](663608.htm){target="_self"}                                        |
|                                                                               |
| [Comparison Operators](facomparison_operators.htm){target="_self"}            |
|                                                                               |
| [COMPRESS](dp_compress.htm){target="_self"}                                   |
|                                                                               |
| [CONCATENATE](dp_concatenate.htm){target="_self"}                             |
|                                                                               |
| [Constants used in Geometry                                                   |
| Functions](dp_constants_used_in_geometry_functions.htm){target="_self"}       |
|                                                                               |
| [Constants used in Miscellaneous                                              |
| Functions](dp_constants_misc.htm){target="_self"}                             |
|                                                                               |
| [Constants used in Text Functions](dp_constants_text.htm){target="_self"}     |
|                                                                               |
| [CONVERTTEXTCOLLECTION](dp_converttextcollection.htm){target="_self"}         |
|                                                                               |
| [CORREL](dp_correl.htm){target="_self"}                                       |
|                                                                               |
| [COS](dp_cos.htm){target="_self"}                                             |
|                                                                               |
| [COUNT](dp_count.htm){target="_self"}                                         |
|                                                                               |
| [COVAR](dp_covar.htm){target="_self"}                                         |
|                                                                               |
| [CREATECOLLECTION](dp_createcollection.htm){target="_self"}                   |
|                                                                               |
| [CREATEPOINT](dp_createpoint.htm){target="_self"}                             |
|                                                                               |
| [CREATEPOLYGON](dp_createpolygon.htm){target="_self"}                         |
|                                                                               |
| [CREATEPOLYLINE](dp_createpolyline.htm){target="_self"}                       |
|                                                                               |
| [CREATETEXTPOINT](dp_createtextpoint.htm){target="_self"}                     |
|                                                                               |
| [DATE](dp_date.htm){target="_self"}                                           |
|                                                                               |
| [DAY](dp_day.htm){target="_self"}                                             |
|                                                                               |
| [DEGREES](dp_degrees.htm){target="_self"}                                     |
|                                                                               |
| [DENSIFY](dp_densify.htm){target="_self"}                                     |
|                                                                               |
| [DEVSQ](dp_devsq.htm){target="_self"}                                         |
|                                                                               |
| [DISPLAYSCALE](dp_displayscale.htm){target="_self"}                           |
|                                                                               |
| [DISTANCE](dp_distance.htm){target="_self"}                                   |
|                                                                               |
| [DOTDENSITY](dp_dotdensity.htm){target="_self"}                               |
|                                                                               |
| [ENDPOINT](dp_endpoint.htm){target="_self"}                                   |
|                                                                               |
| [EVEN](dp_even.htm){target="_self"}                                           |
|                                                                               |
| [EXP](dp_exp.htm){target="_self"}                                             |
|                                                                               |
| [EXTERIOR](dp_exterior.htm){target="_self"}                                   |
|                                                                               |
| [FALSE](dp_false.htm){target="_self"}                                         |
|                                                                               |
| [FILENAME](dp_filename.htm){target="_self"}                                   |
|                                                                               |
| [FILEPATH](dp_filepath.htm){target="_self"}                                   |
|                                                                               |
| [FILTERAREAL](dp_filterareal.htm){target="_self"}                             |
|                                                                               |
| [FILTERLINEAR](dp_filterlinear.htm){target="_self"}                           |
|                                                                               |
| [FILTERPOINT](dp_filterpoint.htm){target="_self"}                             |
|                                                                               |
| [FIND](dp_find.htm){target="_self"}                                           |
|                                                                               |
| [FIRST](dp_first.htm){target="_self"}                                         |
|                                                                               |
| [FLOOR](dp_floor.htm){target="_self"}                                         |
|                                                                               |
| [FORMATATTRIBUTE](dp_formatattribute.htm){target="_self"}                     |
|                                                                               |
| [FORMATMEAS](dp_formatmeas.htm){target="_self"}                               |
|                                                                               |
| [GEOMEAN](dp_geomean.htm){target="_self"}                                     |
|                                                                               |
| [GEOMETRIES](dp_geometries.htm){target="_self"}                               |
|                                                                               |
| [GRAPHICSTEXTBOX](dp_graphicstextbox.htm){target="_self"}                     |
|                                                                               |
| [GRAPHICSTEXTSTRING](dp_graphicstextstring.htm){target="_self"}               |
|                                                                               |
| [GREEN](dp_green.htm){target="_self"}                                         |
|                                                                               |
| [HARMEAN](dp_harmean.htm){target="_self"}                                     |
|                                                                               |
| [HOLES](dp_holes.htm){target="_self"}                                         |
|                                                                               |
| [HOUR](dp_hour.htm){target="_self"}                                           |
|                                                                               |
| [IF](dp_if.htm){target="_self"}                                               |
|                                                                               |
| [IMAGEFILENAME](dp_imagefilename.htm){target="_self"}                         |
|                                                                               |
| [IMAGEPOLYGON](dp_imagepolygon.htm){target="_self"}                           |
|                                                                               |
| [IN / NOT IN](dp_in__not_in.htm){target="_self"}                              |
|                                                                               |
| [INT](dp_int.htm){target="_self"}                                             |
|                                                                               |
| [IS NULL / IS NOT NULL](dp_is_null__is_not_null.htm){target="_self"}          |
|                                                                               |
| [ISNULL](dp_isnull.htm){target="_self"}                                       |
|                                                                               |
| [LAST](dp_last.htm){target="_self"}                                           |
|                                                                               |
| [LEFT](dp_left.htm){target="_self"}                                           |
|                                                                               |
| [LEN](dp_len.htm){target="_self"}                                             |
|                                                                               |
| [LENGTH](dp_length.htm){target="_self"}                                       |
|                                                                               |
| [LIKE / NOT LIKE](dp_like__not_like.htm){target="_self"}                      |
|                                                                               |
| [LN](dp_ln.htm){target="_self"}                                               |
|                                                                               |
| [LOG](dp_log.htm){target="_self"}                                             |
|                                                                               |
| [LOG10](dp_log10.htm){target="_self"}                                         |
|                                                                               |
| [Logical Operators](falogical_operators.htm){target="_self"}                  |
|                                                                               |
| [LOOKUP](dp_lookup.htm){target="_self"}                                       |
|                                                                               |
| [LOWER](dp_lower.htm){target="_self"}                                         |
|                                                                               |
| [LTRIM](dp_ltrim.htm){target="_self"}                                         |
|                                                                               |
| [MAX](dp_max.htm){target="_self"}                                             |
|                                                                               |
| [MBR](dp_mbr.htm){target="_self"}                                             |
|                                                                               |
| [MEDIAN](dp_median.htm){target="_self"}                                       |
|                                                                               |
| [MERGE](dp_merge.htm){target="_self"}                                         |
|                                                                               |
| [MID](dp_mid.htm){target="_self"}                                             |
|                                                                               |
| [MIN](dp_min.htm){target="_self"}                                             |
|                                                                               |
| [MINUTE](dp_minute.htm){target="_self"}                                       |
|                                                                               |
| [MOD](dp_mod.htm){target="_self"}                                             |
|                                                                               |
| [MONTH](dp_month.htm){target="_self"}                                         |
|                                                                               |
| [MOVE](dp_move.htm){target="_self"}                                           |
|                                                                               |
| [MOVEBYDISTDIR](dp_movebydistdir.htm){target="_self"}                         |
|                                                                               |
| [NEWGUID](dp_newguid.htm){target="_self"}                                     |
|                                                                               |
| [NOMINALMAPSCALE](dp_nominalmapscale.htm){target="_self"}                     |
|                                                                               |
| [NOT](dp_not.htm){target="_self"}                                             |
|                                                                               |
| [NOW](dp_now.htm){target="_self"}                                             |
|                                                                               |
| [NULL](dp_null.htm){target="_self"}                                           |
|                                                                               |
| [ODD](dp_odd.htm){target="_self"}                                             |
|                                                                               |
| [OR](dp_or.htm){target="_self"}                                               |
|                                                                               |
| [ORIENTATION](dp_orientation.htm){target="_self"}                             |
|                                                                               |
| [ORIGIN](dp_origin.htm){target="_self"}                                       |
|                                                                               |
| [PERIMETER](dp_perimeter.htm){target="_self"}                                 |
|                                                                               |
| [PI](dp_pi.htm){target="_self"}                                               |
|                                                                               |
| [PICKLISTDESCRIPTION](dp_picklistdescription.htm){target="_self"}             |
|                                                                               |
| [PICKLISTLOOKUPDESCRIPTION](dp_picklistlookupdescription.htm){target="_self"} |
|                                                                               |
| [PICKLISTLOOKUPVALUE](dp_picklistlookupvalue.htm){target="_self"}             |
|                                                                               |
| [POINTS](dp_points.htm){target="_self"}                                       |
|                                                                               |
| [POWER](dp_power.htm){target="_self"}                                         |
|                                                                               |
| [PROPER](dp_proper.htm){target="_self"}                                       |
|                                                                               |
| [RADIANS](dp_radians.htm){target="_self"}                                     |
|                                                                               |
| [RAND](dp_rand.htm){target="_self"}                                           |
|                                                                               |
| [RED](dp_red.htm){target="_self"}                                             |
|                                                                               |
| [Remarks](remarks.htm){target="_self"}                                        |
|                                                                               |
| [REPLACE](dp_replace.htm){target="_self"}                                     |
|                                                                               |
| [REPT](dp_rept.htm){target="_self"}                                           |
|                                                                               |
| [REVERSE](dp_reverse.htm){target="_self"}                                     |
|                                                                               |
| [RGB](dp_rgb.htm){target="_self"}                                             |
|                                                                               |
| [RIGHT](dp_right.htm){target="_self"}                                         |
|                                                                               |
| [ROUND](dp_round.htm){target="_self"}                                         |
|                                                                               |
| [RTRIM](dp_rtrim.htm){target="_self"}                                         |
|                                                                               |
| [SEARCH](dp_search.htm){target="_self"}                                       |
|                                                                               |
| [SECOND](dp_second.htm){target="_self"}                                       |
|                                                                               |
| [SEGMENTS](dp_segments.htm){target="_self"}                                   |
|                                                                               |
| [SETZ](dp_setz.htm){target="_self"}                                           |
|                                                                               |
| [SIGN](dp_sign.htm){target="_self"}                                           |
|                                                                               |
| [SIMPLIFY](209862.htm){target="_self"}                                        |
|                                                                               |
| [SIN](dp_sin.htm){target="_self"}                                             |
|                                                                               |
| [SMOOTH](209856.htm){target="_self"}                                          |
|                                                                               |
| [SPIN](dp_spin.htm){target="_self"}                                           |
|                                                                               |
| [SQR](dp_sqr.htm){target="_self"}                                             |
|                                                                               |
| [SQRT](dp_sqrt.htm){target="_self"}                                           |
|                                                                               |
| [STARTPOINT](dp_startpoint.htm){target="_self"}                               |
|                                                                               |
| [STATUS](dp_status.htm){target="_self"}                                       |
|                                                                               |
| [STDEV](dp_stdev.htm){target="_self"}                                         |
|                                                                               |
| [STDEVP](dp_stdevp.htm){target="_self"}                                       |
|                                                                               |
| [String Concatenation                                                         |
| Operator](fastring_concatenation_operator.htm){target="_self"}                |
|                                                                               |
| [SUM](dp_sum.htm){target="_self"}                                             |
|                                                                               |
| [TAN](dp_tan.htm){target="_self"}                                             |
|                                                                               |
| [TIME](dp_time.htm){target="_self"}                                           |
|                                                                               |
| [TODAY](dp_today.htm){target="_self"}                                         |
|                                                                               |
| [TRIM](dp_trim.htm){target="_self"}                                           |
|                                                                               |
| [TRUE](dp_true.htm){target="_self"}                                           |
|                                                                               |
| [TRUNC](dp_trunc.htm){target="_self"}                                         |
|                                                                               |
| [Unary Operators](faunary_operators.htm){target="_self"}                      |
|                                                                               |
| [UNIT](dp_unit.htm){target="_self"}                                           |
|                                                                               |
| [UPPER](dp_upper.htm){target="_self"}                                         |
|                                                                               |
| [VALUE](dp_value.htm){target="_self"}                                         |
|                                                                               |
| [VAR](dp_var.htm){target="_self"}                                             |
|                                                                               |
| [VARP](dp_varp.htm){target="_self"}                                           |
|                                                                               |
| [WEEKDAY](dp_weekday.htm){target="_self"}                                     |
|                                                                               |
| [X function](dp_x_function.htm){target="_self"}                               |
|                                                                               |
| [XOR](dp_xor.htm){target="_self"}                                             |
|                                                                               |
| [Y function](dp_y_function.htm){target="_self"}                               |
|                                                                               |
| [YEAR](dp_year.htm){target="_self"}                                           |
|                                                                               |
| [Z function](dp_z_function.htm){target="_self"}                               |
|                                                                               |
| [\| (Bitwise OR)](dp__bitwise_or.htm){target="_self"}                         |
|                                                                               |
| [\~ (Bitwise NOT)](dp__bitwise_not.htm){target="_self"}                       |
+-------------------------------------------------------------------------------+
