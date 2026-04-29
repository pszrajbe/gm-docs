##### Implicit Cross Tabulation Example {#t367082 .heading5}

**Implicit Cross Tabulation** is used to extract meaningful results from
from two to six layers of data. It can reveal, for example,

- intersections of zones
- common or uncommon combinations of zones
- degrees of change in cell values

### Using Implicit Cross Tabulation to Locate Errors {#using-implicit-cross-tabulation-to-locate-errors .heading3}

The following example illustrates the use of **Implicit Cross
Tabulation** to locate areas in which dwellings in one grid layer fall
on property lines in another grid layer. The command generates legend
text to describe the coincidences of individual zones from the **Source
layers**.

![](o367497.png){#f367497 .hgdalloutputslinkedgeomediatemplate
height="200" width="520" vspace="0" hspace="0" align="bottom"
border="0"}

Note the presence of value \"3\" in the \"Errors\" layer, denoting the
intersection of a property line and a dwelling.

#### Using Implicit Cross Tabulation to Detect Change {#using-implicit-cross-tabulation-to-detect-change .heading4}

In this example, areas of change in forest cover between 1945 and 1992
must be identified. First, the problem is broken down conceptually:

![](o367498.png){#f367498 .hgdalloutputslinkedgeomediatemplate
height="122" width="307" vspace="0" hspace="0" align="bottom"
border="0"}

Use **Implicit Cross Tabulation** to reveal areas of change. The
**Result layer** includes a descriptive legend:

![](o367499.png){#f367499 .hgdalloutputslinkedgeomediatemplate
height="248" width="471" vspace="0" hspace="0" align="bottom"
border="0"}

There are four possible zones of overlap:

- VOID: Cells in which both the 1992 and 1945 **Source layers** do not
  contain forest cover. This indicates no change.  
- Zone 1: Cells in the 1992 **Source layer** contain forest cover, but
  cells in the 1945 **Source layer** do not. This indicates an increase
  in forest cover.  
- Zone 2: Cells in the 1992 **Source layer** do not contain forest
  cover, but cells in the 1945 **Source layer** do. This indicates a
  loss of forest cover.  
- Zone 3: Cells in both the 1992 and 1945 **Source layers** contain
  forest cover. This indicates no change.

[Implicit Cross
Tabulation](implicitcrosstabulation-details.htm "Implicit Cross Tabulation"){#h367500
.jumptemplate target="_self"}

[Implicit Cross Tabulation
Troubleshooting](implicitcrosstabulation-errors.htm "Implicit Cross Tabulation Troubleshooting"){#h367496
.jumptemplate target="_self"}
