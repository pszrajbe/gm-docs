### Remarks

\
Use start_num to skip a specified number of characters. For example,
suppose you are working with the text string
\"AYF0093.YoungMensApparel\". To find the number of the first \"Y\" in
the descriptive part of the text string, set start_num equal to 8 so
that the serial-number portion of the text is not searched. FIND begins
with character 8, finds find_text at the next character, and returns the
number 9. FIND always returns the number of characters from the start of
within_text, counting the characters you skip if start_num is greater
than 1.\
\

If find_text does not appear in within_text, FIND return 0 value.\
\

If start_num is not greater than zero, FIND assume value 1.\
\

If start_num is greater than the length of within_text, FIND return 0
value.\
