#### Fill Gaps {#t367387 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Zone \> Fill
Gaps.**

The **Fill Gaps** command fills VOID areas between area features with
values that match the values of each source feature.

### Inputs {#inputs .heading3}

The **Source layer** typically has groups of cells that comprise an
area-based phenomenon, such as deposits of glacial till, parcels of land
or the area of fields of various crop types, with gaps between adjacent
area features. The **Source layer** can be of
[fixed-point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} or
[floating-point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} data.

### Results {#results .heading3}

The **Result layer** will be similar to the **Source layer**, but with
the gaps between area features filled with the values of the area
features that bound them. The data type can be fixed or floating,
matching the **Source layer**. This command does not
[interpolate](glossary.htm#o368996 "Interpolation"){#h370360
.jumptemplate target="_self"} any new values: the **Result layer** will
contain the same number of [zones](glossary.htm#o368999 "Zone"){#h369018
.jumptemplate target="_self"} as the **Source layer** minus the VOID
zone, as all void values are replaced.

[Fill Gaps Example](fillgaps-example.htm "Fill Gaps Example"){#h368247
.jumptemplate target="_self"}
