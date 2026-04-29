#### Overlay {#t367366 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Visualization \>
Overlay.**

The **Overlay** command creates a new grid layer by effectively
overlaying two to six grid layers. The process is analogous to placing
maps, one on top of another, on a light table, aligning them to a common
coordinate system, and creating a new map from the visible result.
Within this analogy, cells with data value VOID are \"transparent\" and
all other cells are \"opaque.\"

### Inputs {#inputs .heading3}

The **Overlay** command takes a minimum of two, and a maximum of six,
**Source layers**. The **Source layers** must have extents with a
minimum of one cell overlap. **Source layers** can be either [fixed
point](glossary.htm#o368992 "Fixed-Point Number"){#h369053 .jumptemplate
target="_self"} or [floating
point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"}. If any of the **Source layers** are
floating point, the **Result layer** will be floating point.

If the same data value appears in two or more **Source layers**, they
will be merged into a single
[zone](glossary.htm#o368999 "Zone"){#h369018 .jumptemplate
target="_self"} (single color) in the **Result layer,** and the text
from the topmost **Source layer** is used. To avoid this, ensure that
the **Source layer**s do not have data values in common. This can be
accomplished by using the
**[Recode](recode-details.htm "Recode"){#h367473 .jumptemplate
target="_self"}** command to preprocess the **Source layers**.

### Results {#results .heading3}

The **Overlay** command produces a **Result layer** with all the
non-VOID values of the top **Source layer**, and, for each VOID cell of
the top **Source layer**, the first encountered non-VOID value of the
**Source layers** beneath. Clearly, the order in which the layers are
stacked determines the results.

If an attribute is specified for one or more of the input grid layers,
then all color information will be lost and a default color scheme of
black to white will be applied to the output grid layer. The grid [Edit
Window](editwindow-details.htm "Edit"){#h367599 .jumptemplate
target="_self"} can be used to apply colors to the **Result layer**.

### Details {#details .heading3}

When the **Overlay without mosaic** option is selected, the extents of
the **Result layer** will be equal to the intersection of the extents of
the S**ource layers**. When **Overlay without mosaic** is de-selected,
the extents of the **Result layer** will be the union, or the mosaic, of
the extents of the **Source layers**.

[Overlay Example](overlay-example.htm "Overlay Example"){#h368197
.jumptemplate target="_self"}
