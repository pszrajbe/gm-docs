## Spatial Query Dialog Box {#t131880 .heading2}

The **Spatial Query** dialog box allows you to define and save new
[spatial](javascript:toggleInline('131324') "spatial analysis"){#h131324
.expandinginlinetemplate target="_self"}[ The ability to combine the
basic data elements in the form of a question so that you can determine
the spatial relationships that exist between features. You can perform
spatial analysis by using buffer zones, queries, and thematic displays.
For example, you can run a query to locate all stores that have an area
greater than 5,000 sq. feet. Then you can create one-, three-, and
five-mile buffer zones around those stores.]{#d131324 .expandinginline
style="display:none"}
[queries](javascript:toggleInline('130884') "query"){#h130884
.expandinginlinetemplate target="_self"}[ To request information from a
database; also the request itself. You run queries on feature classes
and on other queries. You can define both attribute filter and spatial
queries. Labels and joins can also be stored as queries.]{#d130884
.expandinginline style="display:none"}. This dialog box appears when you
select **Analysis \> Spatial \> Spatial Query** or when you select the
**Spatial Query** button from the control. A spatial query can be
defined using feature classes or queries from different
[warehouses](javascript:toggleInline('130799') "warehouse"){#h130799
.expandinginlinetemplate target="_self"}[ Source of geographic data for
the software.]{#d130799 .expandinginline style="display:none"} .

### Dialog Box Options {#dialog-box-options .heading3}

### **Select features in** {#select-features-in .heading3}

Allows you to select the warehouse and feature class that you want to
query.

**Filter** button

Selecting this button opens the
**[Filter](filter_dialog_box_gmp.htm "Filter Dialog"){#h131695
.jumptemplate target="_self"}** dialog box so that you can restrict your
query to elements of a feature class with selected
[attributes](javascript:toggleInline('130934') "attribute"){#h130934
.expandinginlinetemplate target="_self"}[ A column or field in a
database table; nongraphic information stored in a table and linked to a
feature.]{#d130934 .expandinginline style="display:none"} .

**That**

Allows you to select the [spatial
operator](javascript:toggleInline('131730') "spatial operator"){#h131730
.expandinginlinetemplate target="_self"}[ A symbol or expression in a
database query that represents the spatial relationship between two
geometries.]{#d131730 .expandinginline style="display:none"} for your
query. If you select the **are within distance of** operator, the
**Distance** box and the **Units** drop-down list become active. See
[Spatial Operators for
Queries](spatial_operators_for_queries.htm "Spatial Operators for Queries"){#h131703
.jumptemplate target="_self"} for more information.

**Not**

Select (box is checked) to return the elements from the first/top input
feature class or query that were not found by the selected operator.

**Distance**

Allows you to type the distance to be used for the query. The default is
1.

**Units**

Allows you to select the unit of measure appropriate for the distance
you typed. The default is set with **Tools \> Options**.

**Operator graphic**

Displays the graphic representation of the spatial operator you
selected.

**Features in**

Allows you to select a second feature class to use as the spatial
comparison for the first feature class.

**Filter** button

Selecting this button opens the **Filter** dialog box so that you can
restrict your query to elements of the second feature class with
selected attributes.

**Output spatial query as**

**Query name**

Displays a default name for the query. You can change the name by typing
a new name. All queries are named and saved in the GeoWorkspace.

**Description**

Allows you to type a description of the query. This is optional.

**Display query in map window**

Select to display the query in a map window.

**Map window name**

Type a new map window name, or select an existing map window in which to
display the query.

**Style**

Accesses the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** dialog box.  This allows you to define
the style in which to display the query.

**Display query in data window**

Select to display the query in a data window.

**Data window name**

Key in a new data window, or select an existing data window in which to
display the query.
