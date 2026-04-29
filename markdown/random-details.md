#### Random Sample {#t367220 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Statistical \>
Random Sample.**

The **Random Sample** command samples the non-VOID data values of a
**Source layer**, returning a **Result layer** having a randomly
determined subset of the data of the input layer.

### Inputs {#inputs .heading3}

The command requires one input layer, of
[fixed-point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} or
[floating-point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} values.

### Results {#results .heading3}

The **Result layer** has the same extents, projection, and cell
resolution as the **Source layer**, and is of the same data type.

### Details {#details .heading3}

The **Select point(s)** parameter specifies the number of data points
that will be randomly sampled from the **Source layer**. A copy of the
**Source layer** will be returned if there are fewer non-VOID cells than
the specified number of sample cells.

**Random Sample** uses a stratified random sampling protocol, rather
than completely random sampling.

[Random Sample
Example](random-example.htm "Random Sample Example"){#h367783
.jumptemplate target="_self"}

[Random Sample
Troubleshooting](random-errors.htm "Random Sample Troubleshooting"){#h367784
.jumptemplate target="_self"}
