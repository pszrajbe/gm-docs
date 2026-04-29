# EquijoinPipe

[EquijoinPipe ]{style="font-weight: bold;"}is a pipe object that joins
two recordsets based on a join field(s). It creates a new recordset
containing all fields of the two input recordsets based on the equality
of values from the inputs.

[Typelib: ]{style="font-weight: bold;"}PDBPipe  [ProgID:
]{style="font-weight: bold;"}GeoMedia.EquijoinPipe

+----------------------------------+-------------------------+--------+
| Properties:                      |                         |        |
+----------------------------------+-------------------------+--------+
| JoinFieldNames                   | Variant                 | r/w    |
+----------------------------------+-------------------------+--------+
| JoinType                         | Long                    | r/w    |
+----------------------------------+-------------------------+--------+
| LeftRecordset                    | GRecordset              | r/w    |
+----------------------------------+-------------------------+--------+
| OutputRecordset                  | GRecordset              | r      |
+----------------------------------+-------------------------+--------+
| RightRecordset                   | GRecordset              | r/w    |
+----------------------------------+-------------------------+--------+
