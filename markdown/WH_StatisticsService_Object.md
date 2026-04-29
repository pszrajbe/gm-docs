# StatisticsService Object

### Description

The **StatisticsService** object provides summary and range information
on a column of numeric values in a database table. The
**StatisticsService** object requires a recordset and the name of a
numeric field in that recordset as input before calculating statistics.
After supplying the input, referencing specific properties or executing
methods of the **StatisticsService** object performs the calculations.

------------------------------------------------------------------------

**Note**: The input recordset must be sorted on the field for which
statistics are calculated. Otherwise, results are unpredictable.

------------------------------------------------------------------------

Methods for the **StatisticsService** object perform the following:

- Return a specified number of ranges for input field values divided by
  equal record counts.
- Return a specified number of ranges for input field values divided by
  equal ranges.
- Return a specified number of ranges for input field values divided by
  standard deviations.

Properties for the **StatisticsService** object provide controls and
perform calculations for the following:

- Specify the input recordset and numeric field (table column) within
  that recordset on which to perform the calculations.
- Return statistical calculations (average, sum, and so forth) made on
  the input numeric field.
