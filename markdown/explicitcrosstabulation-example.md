##### Explicit Cross Tabulation Example {#t367071 .heading5}

### Using Explicit Cross Tabulation to Reveal Intersections of Features {#using-explicit-cross-tabulation-to-reveal-intersections-of-features .heading3}

**Explicit Cross Tabulation** is used to identify the intersection of
two or more phenomena in the **Source layers**. In the following
example, **Explicit Cross Tabulation** assigns the value \"1\" to the
intersection of cells with the value of \"2004\" in the \"Final Four
Lanes\" layer and the value \"3001\" in the \"Just Rivers\" layer. The
**Result layer**, \"A\", identifies locations that will require bridges.

![](o367478.png){#f367478 .hgdalloutputslinkedgeomediatemplate
height="191" width="500" vspace="0" hspace="0" align="bottom"
border="0"}

### Using Explicit Cross Tabulation to Locate Roads Prone to Flooding {#using-explicit-cross-tabulation-to-locate-roads-prone-to-flooding .heading3}

The **Result layer** \"FloodRoads\" is the product of executing
**Explicit Cross Tabulation** on the **Source layers** \"Roads\" (urban
roads have value \"2000\", two-lane highways have value \"2002\",
four-lane highways have value \"2004\"), and \"1945-95 Flood\"
(flood-prone areas have value \"1000\").

![](o367479.png){#f367479 .hgdalloutputslinkedgeomediatemplate
height="243" width="396" vspace="0" hspace="0" align="bottom"
border="0"}

\"2001\" identifies urban roads at risk during floods. This value was
assigned to cells with the value \"2000\" in the \"Roads\" layer and
\"1000\" in the \"1945-95 Flood\" layer.

\"2003\" identifies two-lane highways at risk during floods. This value
was assigned to cells with the value \"2002\" in the \"Roads\" layer and
\"1000\" in the \"1945-95 Flood\" layer.

\"2005\" identifies four-lane highways at risk during floods. This value
was assigned to cells with the value \"2004\" in the \"Roads\" layer and
\"1000\" in the \"1945-95 Flood\" layer.

### Using Explicit Cross Tabulation to Perform Boolean Searches {#using-explicit-cross-tabulation-to-perform-boolean-searches .heading3}

**Explicit Cross Tabulation** can be used to perform Boolean searches on
layer data. For example, in the planning of a vineyard, **Explicit Cross
Tabulation** can assign a value of \"1\" to all cells representing
favorable characteristics for growing grapes. **Explicit Cross
Tabulation** can be used to identify those cells in which the soil type,
soil moisture, surface slope, and surface orientation values are
optimal. Less favorable sites can be assigned different values, and
unfavorable sites can be assigned the value \"VOID\".

[Explicit Cross
Tabulation](explicitcrosstabulation-details.htm "Explicit Cross Tabulation"){#h367480
.jumptemplate target="_self"}
