# GMDataView

[GMDataView]{style="font-weight: bold;"} is an ActiveX control that
provides a formated view of the nongraphic attributes of features,
divided vertically by columns, horizontally by rows.

[Typelib:]{style="font-weight: bold;"} GMDataView    [ProgID:
]{style="font-weight: bold;"}GMDataView

+---------------------------------------------+---------------+-----+
| Properties:                                 |               |     |
+---------------------------------------------+---------------+-----+
| Caption                                     | String        | r/w |
+---------------------------------------------+---------------+-----+
| Parent                                      | Object        | r/w |
+---------------------------------------------+---------------+-----+
| SelectedCellColumnCount                     | Long          | r   |
+---------------------------------------------+---------------+-----+
| SelectedCellCount                           | Long          | r   |
+---------------------------------------------+---------------+-----+
| SelectedCellRowCount                        | Long          | r   |
+---------------------------------------------+---------------+-----+
| SelectedColumnCount                         | Long          | r   |
+---------------------------------------------+---------------+-----+
| SelectedRowCount                            | Long          | r   |
+---------------------------------------------+---------------+-----+
| SelectionType                               | Long          | r   |
+---------------------------------------------+---------------+-----+
| TotalColumnCount                            | Long          | r   |
+---------------------------------------------+---------------+-----+
| TotalRowCount                               | Long          | r   |
+---------------------------------------------+---------------+-----+

 

+-------------------------------------+-----------------+
| Methods:                            |                 |
+-------------------------------------+-----------------+
| AddToSelectedCells                  | \[in\]Long      |
|                                     | numberOfCells,\ |
|                                     | \[in\]Variant   |
|                                     | rows,\          |
|                                     | \[in\]Variant   |
|                                     | columns         |
+-------------------------------------+-----------------+
| AddToSelectedColumns                | \[in\]Long      |
|                                     | column,\        |
|                                     | \[in\]Variant   |
|                                     | columns         |
+-------------------------------------+-----------------+
| AddToSelectedRows                   | \[in\]Long      |
|                                     | numows,\        |
|                                     | \[in\]Variant   |
|                                     | rows            |
+-------------------------------------+-----------------+
| BookmarkToRowNumber                 | \[in\]Variant   |
|                                     | recordId,\      |
|                                     | \[out\]Long row |
+-------------------------------------+-----------------+
| ColumnNumberToFieldName             | \[in\]Long      |
|                                     | column,\        |
|                                     | \[out\]String   |
|                                     | fieldname       |
+-------------------------------------+-----------------+
| FieldNameToColumnNumber             | \[in\]String    |
|                                     | fieldname,\     |
|                                     | \[out\]Long     |
|                                     | column          |
+-------------------------------------+-----------------+
| GetActiveCell                       | \[out\]Long     |
|                                     | row,\           |
|                                     | \[out\]Long     |
|                                     | column          |
+-------------------------------------+-----------------+
| GetCellAttributes                   | \[in\]Long      |
|                                     | row,\           |
|                                     | \[in\]Long      |
|                                     | column,\        |
|                                     | \[out\]Long     |
|                                     | dataType,\      |
|                                     | \[out\]Boolean  |
|                                     | readOnly        |
+-------------------------------------+-----------------+
| GetCellString                       | \[in\]Long      |
|                                     | row,\           |
|                                     | \[in\]Long      |
|                                     | column,\        |
|                                     | \[out\]String   |
|                                     | pText           |
+-------------------------------------+-----------------+
| GetColumnName                       | \[in\]Long      |
|                                     | column,\        |
|                                     | \[out\]String   |
|                                     | columnName      |
+-------------------------------------+-----------------+
| GetColumnType                       | \[in\]Long      |
|                                     | column,\        |
|                                     | \[out\]Long     |
|                                     | attrType        |
+-------------------------------------+-----------------+
| GetColumnWidth                      | \[in\]Long      |
|                                     | column,         |
+-------------------------------------+-----------------+
| GetRecordset                        | \[out\]Object   |
|                                     | recordset       |
+-------------------------------------+-----------------+
| GetSelectedCellRange                | \[out\]Long     |
|                                     | topRow,\        |
|                                     | \[out\]Long     |
|                                     | topColumn,\     |
|                                     | \[out\]Long     |
|                                     | buttomRow,\     |
|                                     | \[out\]Long     |
|                                     | buttomColumn    |
+-------------------------------------+-----------------+
| GetSelectedCells                    | \[out\] Variant |
|                                     | rows,\          |
|                                     | \[out\]Variant  |
|                                     | columns,\       |
|                                     | \[out\] Variant |
|                                     | recordids,\     |
|                                     | \[out\] Variant |
|                                     | fieldnames      |
+-------------------------------------+-----------------+
| GetSelectedColumns                  | \[out\]Variant  |
|                                     | columns,\       |
|                                     | \[out\]Variant  |
|                                     | fldnames        |
+-------------------------------------+-----------------+
| GetSelectedRows                     | \[out\]Variant  |
|                                     | rows,\          |
|                                     | \[out\]Variant  |
|                                     | recordids       |
+-------------------------------------+-----------------+
| HideColumn                          | \[in\]Long      |
|                                     | column          |
+-------------------------------------+-----------------+
| IsCellHypertext                     | \[in\]Long      |
|                                     | row,\           |
|                                     | \[in\]Long      |
|                                     | column,\        |
|                                     | \[out\]Boolean  |
|                                     | isHypTxt        |
+-------------------------------------+-----------------+
| IsColumnHidden                      | \[in\]Long      |
|                                     | column,\        |
|                                     | \[out\]Boolean  |
|                                     | hidden          |
+-------------------------------------+-----------------+
| MoveRows                            | \[in\]Long      |
|                                     | count,\         |
|                                     | \[in\]Variant   |
|                                     | from,\          |
|                                     | \[in\]Long to   |
+-------------------------------------+-----------------+
| Refresh                             |                 |
+-------------------------------------+-----------------+
| RemoveFromSelectedCells             | \[in\]Long      |
|                                     | numCells,\      |
|                                     | \[in\]Variant   |
|                                     | rows,\          |
|                                     | \[in\]Variant   |
|                                     | columns         |
+-------------------------------------+-----------------+
| RemoveFromSelectedColumns           | \[in\]Long      |
|                                     | numCol,\        |
|                                     | \[in\]Variant   |
|                                     | columns         |
+-------------------------------------+-----------------+
| RemoveFromSelectedRows              | \[in\]Long      |
|                                     | numRows,\       |
|                                     | \[in\]Variant   |
|                                     | rows            |
+-------------------------------------+-----------------+
| RowNumberToBookmark                 | \[in\]Long      |
|                                     | row,\           |
|                                     | \[out\]Variant  |
|                                     | recordid        |
+-------------------------------------+-----------------+
| SelectAllRows                       |                 |
+-------------------------------------+-----------------+
| SetColumnName                       | \[in\]Long      |
|                                     | column,\        |
|                                     | \[in\]String    |
|                                     | colName         |
+-------------------------------------+-----------------+
| SetColumnWidth                      | \[in\]Long      |
|                                     | column,\        |
|                                     | \[in\]Long      |
|                                     | colWidth        |
+-------------------------------------+-----------------+
| SetRecordset                        | \[in\] Object   |
|                                     | database,\      |
|                                     | \[in\]String    |
|                                     | Caption,\       |
|                                     | \[in\]Object    |
|                                     | recordset       |
+-------------------------------------+-----------------+
| ShowColumn                          | \[in\]Long      |
|                                     | column          |
+-------------------------------------+-----------------+
| UnselectAll                         |                 |
+-------------------------------------+-----------------+
| ViewRow                             | \[in\]Long      |
|                                     | row,\           |
|                                     | \[in\]Long      |
|                                     | position        |
+-------------------------------------+-----------------+
