**JoinType Constants**

**Constant Value Meaning**

*gmejpInner* 1 Joins on fields specified by JoinFieldNames and discards
unmatched rows. This is the default.

***gmejpLeftOuter*** 2 Preserves unmatched rows in left recordset.

***gmejpRightOuter*** 3 Preserves unmatched rows in right recordset.

***gmejpFullOuter*** 4 Preserves unmatched rows in both recordsets.

***gmejpUnion*** 5 Creates an output recordset where each output record
has the contents of one of the rows from each of the two input
recordsets. Nulls are filled in for missing values.
