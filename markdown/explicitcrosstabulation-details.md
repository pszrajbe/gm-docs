#### Explicit Cross Tabulation {#t367070 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Classification
\>** **Explicit Cross Tabulation.**

The **Explicit Cross Tabulation** command answers the question, \"Where
do phenomena in grid layer 1 coincide with phenomena in grid layer 2?\"
(and grid layer 3? and grid layer 4?\...) The command cross-tabulates
unlimited combinations of values, in up to six **Source layers**, cell
by cell, producing a **Result layer** of designated values.

**Explicit Cross Tabulation** assigns values based on user-specified
combinations of values in the **Source layers**. In the example below,
the Result layer will have exactly three data values. Those cells that
coincide spatially with cells having value \"30\" in the **Roads**
layer, \"4\" in the **Hydrology** layer, and \"500\" in the **Urban**
layer will have value \"1.\" Those cells that coincide spatially with
cells having value \"30\" in the **Roads** layer, \"VOID\" in the
**Hydrology** layer, and \"500\" in the **Urban** layer will have value
\"2.\" All other cells in the Result layer will have value \"VOID.\" Use
the Arrow Keys to navigate the Grid.

![](o367476.png){#f367476 .hgdalloutputslinkedgeomediatemplate
height="366" width="548" vspace="0" hspace="0" align="bottom"
border="0"}

Value combinations not specified in the dialog box are assigned the
value \"VOID.\" The legend texts of the **Source layers** are combined
and represented in the legend of the **Result layer**.

### Inputs {#inputs .heading3}

**Source layers** used with this command commonly represent different
thematic data. **Source layers** may contain either
[floating](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"}- or
[fixed-point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} values; input layers do not have to be
uniformly one or the other.

### Results {#results .heading3}

The nature of the **Result layer** values will depend on the values
specified in the **Assigning:** column of the dialog box; if any values
specified are floating point, all values in the **Result layer** will be
floating point.

This command works only if the **Source layers** contain at least one
common cell.

[Explicit Cross Tabulation
Example](explicitcrosstabulation-example.htm "Explicit Cross Tabulation Example"){#h367477
.jumptemplate target="_self"}
