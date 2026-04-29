##### Fill Pits Example {#t367287 .heading5}

### Filling Single-Cell Pits (Sinks) {#filling-single-cell-pits-sinks .heading3}

Many DEMs contain survey or
[interpolation](glossary.htm#o368996 "Interpolation"){#h370360
.jumptemplate target="_self"} errors that result in pits (also called
single-cell sinks). These pits can disrupt the path of algorithms that
move cell by cell through the grid layer, causing unexpected results
from surface analysis.

There may be times when some or all of the single-cell pits are real.
Use the [Calculator](calculator-details.htm "Calculator"){#h367433
.jumptemplate target="_self"} to subtract the **Source layer** DEM from
the filled DEM. Non-zero values will be the cells that have changed.
Determine which cells are true sinks, and make a univalued layer of
these cells, then use the **Calculator** to subtract these differences
back from the filled DEM.

An alternate solution to subtracting the differences of the true sinks
from the filled DEM is to run the
**[Clump](clump-details.htm "Clump"){#h367474 .jumptemplate
target="_self"}** command to assign a unique identifier to each true
sink cell. Next, use the **[Zonal
Score](zonalscore-details.htm "Zonal Score"){#h367799 .jumptemplate
target="_self"}** command to assign the original elevation value to the
true sink cells. Finally, use the
**[Overlay](overlay-details.htm "Overlay"){#h367896 .jumptemplate
target="_self"}** command to cover the filled DEM with the original sink
values.

[Fill Pits](fillpits-details.htm "Fill Pits"){#h367886 .jumptemplate
target="_self"}
