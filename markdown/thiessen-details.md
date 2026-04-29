#### Thiessen {#t367090 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Classification
\> Thiessen.**

The **Thiessen** command generates [Thiessen/Voronoi
polygons](glossary.htm#o369009 "Thiessen or Voronoi polygons"){#h370601
.jumptemplate target="_self"}, using as input a **Source layer** of
sparse points or clusters of points.

### Inputs {#inputs .heading3}

The **Thiessen** command takes as input a **Source layer** of sparse
points or clusters of points. Each point (or cluster) must have a unique
value. When this is not the case, the
**[Clump](clump-details.htm "Clump"){#h367474 .jumptemplate
target="_self"}** command can be used to create a layer with unique
identifiers for each point or cluster. Non-data cells should have the
value \"VOID.\"

### Results {#results .heading3}

The **Result layer** depicts Thiessen or Voronoi poloygons. Each point
or cluster in the Source layer results in a polygon in the Result layer.
The boundaries of the polygons are line segments that are equidistant
from adjacent points. One characteristic of Thiessen polygons is that
all the points within a Thiessen polygon are closer to the source point
of that polygon than to any other source point in the layer.

### Details {#details .heading3}

Checking the **Thiessen polygon boundaries only** option will generate a
**Result layer** containing VOID polygons framed by lines of cells with
a value of \"1\". Leaving the option unchecked generates a **Result
layer** of polygons, the cells of each polygon having the value of the
**Source layer** point (or cluster) that generated it.

[Thiessen Example](thiessen-example.htm "Thiessen Example"){#h367513
.jumptemplate target="_self"}
