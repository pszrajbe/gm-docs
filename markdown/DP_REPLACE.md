###### REPLACE {#t252819 .heading6}

[REPLACE
Example](http://community.hexagongeospatial.com/t5/Shared-Samples/REPLACE-Example-Functional-Attributes/ta-p/3262){.jumptonewwindow
target="_blank"}

[Constants used in Text
Functions](dp_constants_text.htm "Constants used in Text Functions"){#h182981
.jumptemplate target="_self"}

### Description {#description .heading3}

**REPLACE** returns a string where a portion of one string has been
replaced with another string.

### Syntax {#syntax .heading3}

REPLACE(text, search_string, replace_string)

or

REPLACE(text, search_string, replace_string, start)

or

REPLACE(text, search_string, replace_string, start, occurrence)

or

REPLACE(text, search_string, replace_string, start, occurrence,
exactmatch)

### Elements {#elements .heading3}

+-----------------------------------+-----------------------------------+
| Text                              | The original string in which you  |
|                                   | want to find and replace text.    |
|                                   | This parameter should be          |
|                                   | *gdbText* or *gdbMemo*.           |
+-----------------------------------+-----------------------------------+
| Search_string                     | The text you want to find.        |
+-----------------------------------+-----------------------------------+
| Replace_string                    | The text you want to substitute   |
|                                   | for the search_string.            |
+-----------------------------------+-----------------------------------+
| Start                             | Specifies the character at which  |
|                                   | to start the search. The first    |
|                                   | character in text is character    |
|                                   | number 1. If you omit start, it   |
|                                   | is assumed to be 1. If you use    |
|                                   | the next parameter, Occurrence,   |
|                                   | then this parameter must be       |
|                                   | supplied.                         |
|                                   |                                   |
|                                   | The default value is 1 -- start   |
|                                   | at the beginning.                 |
+-----------------------------------+-----------------------------------+
| Occurrence                        | Specifies the specific instance   |
|                                   | of the search_string to replace.  |
|                                   | The first occurrence starts       |
|                                   | with 1. If you omit occurrence,   |
|                                   | it is assumed to be 0 and all     |
|                                   | occurrences will be replaced. If  |
|                                   | you use the next parameter,       |
|                                   | ExactMatch, then this parameter   |
|                                   | must be supplied.                 |
|                                   |                                   |
|                                   | The default value is 0 -- replace |
|                                   | all occurrences.                  |
+-----------------------------------+-----------------------------------+
| ExactMatch                        | Specifies whether exact,          |
|                                   | case-sensitive matches should be  |
|                                   | used in locating the              |
|                                   | search_string or if               |
|                                   | case-insensitive matches allowing |
|                                   | wildcards should be used.         |
|                                   |                                   |
|                                   | If true, then the search_string   |
|                                   | must find an exact,               |
|                                   | case-sensitive match in the text. |
|                                   | Wildcard characters in the        |
|                                   | search_string, if found, will be  |
|                                   | treated as normal text and will   |
|                                   | be replaced.                      |
|                                   |                                   |
|                                   | If false, then case will be       |
|                                   | ignored and the same wildcards    |
|                                   | that are used for the SEARCH      |
|                                   | function are honored here.        |
|                                   |                                   |
|                                   | The default value is false --     |
|                                   | ignore case and honor wildcard    |
|                                   | characters when searching.        |
+-----------------------------------+-----------------------------------+

### Return Type {#return-type .heading3}

gdbMemo if at least one input parameter is *gdbMemo*, otherwise
*gdbText*.

### Remarks {#remarks .heading3}

The input string(s) must be type of *gdbText* or *gdbMemo*.

If the text or search_string is NULL, then the text string will be
returned unmodified.

If the input string is *gdbText*, and the result of the REPLACE
operation yields a string that is longer than 255 characters, the string
is truncated.

### Examples: {#examples .heading3}

**REPLACE(Input.STATE_NAME, \'A\', \'**![big a](o291911.png){#f291911
.hgdalloutputslinkedgeomediatemplate height="15" width="9" vspace="0"
hspace="0" align="bottom" border="0"}\')

Replaces all occurrences of the letter A (any case) with the letter Å.
For example, input string California returns as CÅliforniÅ.

**REPLACE(Input.STATE_NAME, \'A\', \'**![big a](o291911.png){#f291911_1
.hgdalloutputslinkedgeomediatemplate height="15" width="9" vspace="0"
hspace="0" align="bottom" border="0"}\',2)

Starting with the second character position (skip the first character),
replace all subsequent occurrences of the letter A (any case) with the
letter Å. For example, input string of Arkansas returns as ArkÅnsÅs.

**REPLACE(Input.STATE_NAME, \'A\', \'**![big a](o291911.png){#f291911_2
.hgdalloutputslinkedgeomediatemplate height="15" width="9" vspace="0"
hspace="0" align="bottom" border="0"}\', 1,3)

Starting with the first character, search for the 3rd occurrence of A
(any case), and replace with the letter Å. For example, the input string
of Alabama would return as AlabÅma.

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
| [TEXT](dp_text.htm){target="_self"}                                           |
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
