#### Group {#t367073 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Classification
\>** **Group**.

The **Group** command divides the Source map values into groups, with
each group defining a zone in the Result layer. The **Group** command is
often used to summarize or simplify complex data, or to create
choropleth maps.

### Inputs {#inputs .heading3}

**Group** can be applied both to
[fixed-point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} and
[floating-point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} data. The **Group** command is most often
applied to layers having a large number of zones.

### Results {#results .heading3}

The values of the Result layer can be either the lowest, middle, or
highest value of the corresponding Source layer group. The command will,
optionally, generate legend text that gives the range of Source layer
values that resulted in each Result layer zone.

The Result layer data values will be either fixed-point or
floating-point, depending on the Source layer.

### Details {#details .heading3}

Group can be applied to all the values in the Source layer, or to a
user-specified interval. Values outside the specified interval will
result in the value VOID in the Result layer.

Source layer values can be divided into groups having equal numbers of
zones, or, into groups with equal ranges of values.

[Group Example](group-example.htm "Group Examples"){#h367481
.jumptemplate target="_self"}

[Group
Troubleshooting](group-errors.htm "Group Troubleshooting"){#h367482
.jumptemplate target="_self"}
