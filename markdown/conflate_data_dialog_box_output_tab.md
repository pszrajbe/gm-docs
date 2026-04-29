#### Conflate Data Dialog Box Output Tab {#t341815 .heading4}

This dialog box displays when you select **Toolbox \> Conflation \>
Conflate Data** and select the **Output** tab.  Use it to specify
whether the conflated output should go to a set of queries or a
warehouse connection.

### Tab Options {#tab-options .heading3}

**Queries**

Outputs the conflated features as queries.  The created geometries are
output to queries with the same names as the feature classes being
conflated.  If connector vectors are generated, they are output to a
query called \"GMFConnectorVectors.\"  If the query name already exists,
a number is appended to the end of the query name.  These queries can be
displayed in a map window to visualize the results of the conflation
process.

**Queries description**

Displays the date, time, and name of the selected link set.

**Warehouse connection**

Outputs the conflated features to the warehouse connection you select in
the text box below this field.
