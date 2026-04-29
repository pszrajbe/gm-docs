# GMDataview Object

### Description

The **GMDataview** object represents a single Data View window. Methods
and properties for this object allow the placement, selection, and
manipulation of data. This data is retrieved as a recordset of the
database. Methods for the **GMDataview** object provide the following
information and controls:

- Add and remove rows, columns, and cells to or from the current select
  set
- Modify cell data and delete recordset rows
- Select, retrieve information from, display, reset the record set
  containing the data to display, and manipulate the data
- Display and hide columns of data and specify column names and widths
- Move record positions within the record set
- Retrieve field names and record set identification numbers (positions
  within the record set) for specified columns and rows in the
  **GMDataview** object
- Retrieve column and row numbers in the **GMDataview** object for
  specified field names and record identification numbers

Properties for the **GMDataview** objects provide the following
information:

- The number of columns, rows, and cells in the current select set
- The total number of columns and rows in the **GMDataview** object
- The selection type and parent object

### Remarks

The **SetRecordset** method populates the **GMDataview** object.
Therefore, create a recordset and use the **SetRecordset** method before
referencing the remaining methods and properties.
