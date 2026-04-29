#### Implicit Cross Tabulation {#t367080 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Classification**
**\> Implicit Cross tabulation**.

The **Implicit Cross Tabulation** command creates a Result layer in
which cell values are assigned based on the combination of values of the
corresponding cells of two to six Source layers. Each unique Source
layer value combination results in a different Result layer value.

In this example, **Implicit Cross Tabulation** combines three department
store territory maps and assigns a unique value to each resulting value
combination:

![](o367492.png){#f367492 .hgdalloutputslinkedgeomediatemplate
height="408" width="459" vspace="0" hspace="0" align="bottom"
border="0"}

The **Result layer** shows the regions in which territories do not
overlap (values \"1\", \"2\", and \"4\"), the regions where two
territories overlap (values \"3\", \"5\", and \"6\"), the regions where
all three territories overlap (value \"7\"), and the region where no
territory exists (\"VOID\"):

![](o367493.png){#f367493 .hgdalloutputslinkedgeomediatemplate
height="223" width="490" vspace="0" hspace="0" align="bottom"
border="0"}

**Implicit Cross Tabulation** is used to identify the regions in which
phenomena coincide. For example, it could be used to find areas of
habitat overlap.

This command works only if the extents of the **Source layers** contain
at least one common cell.

### Inputs {#inputs .heading3}

**Source layers** may contain either
[fixed-point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} or
[floating-point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} values. The greater the number of possible
combinations, the greater the number of resulting
[zones](glossary.htm#o368999 "Zone"){#h369018 .jumptemplate
target="_self"}, and the less meaningful the results. **Implicit Cross
Tabulation** is most commonly used with Source layers having fewer than
fifty zones.

### Results {#results .heading3}

The **Result layer** contains only fixed-point values. The legend of the
**Result layer** includes text, which, for each entry, lists the
combination of Source layer values resulting in that zone.

[Implicit Cross Tabulation
Example](implicitcrosstabulationexample.htm "Implicit Cross Tabulation Example"){#h367495
.jumptemplate target="_self"}

[Implicit Cross Tabulation
Troubleshooting](implicitcrosstabulation-errors.htm "Implicit Cross Tabulation Troubleshooting"){#h367496
.jumptemplate target="_self"}
