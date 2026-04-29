##### Recode Example {#t367085 .heading5}

**Recode** is used when a range of values must be recoded as one value,
or when single or multiple values must be altered. **Recode** is used in
the preparation of mask layers, in which values outside a specified
range are recoded as \"VOID\".

#### Using Recode to Isolate a Feature {#using-recode-to-isolate-a-feature .heading4}

The grid layer below depicts a river system encoded with the value of
\"3000\". Geographers wish to isolate the river system in a new layer.

![](o367503.png){#f367503 .hgdalloutputslinkedgeomediatemplate
height="365" width="431" vspace="0" hspace="0" align="bottom"
border="0"}

**Recode** is applied to the layer, assigning the value \"3001\" to
\"3000\". The **Carry over unaffected zones** option is not selected.
The river system is isolated in **Result layer**, and all values with no
assignment are recoded as \"VOID\".

![](o367504.png){#f367504 .hgdalloutputslinkedgeomediatemplate
height="316" width="446" vspace="0" hspace="0" align="bottom"
border="0"}

#### Using Recode to Extract a Range of Values {#using-recode-to-extract-a-range-of-values .heading4}

The **Source layer** below depicts a local road network.

![](o367505.png){#f367505 .hgdalloutputslinkedgeomediatemplate
height="258" width="416" vspace="0" hspace="0" align="bottom"
border="0"}

Planners wish to create a layer showing only the roadways under
municipal jurisdiction. **Recode** is used to assign a value of \"4\" to
values \"2\" and \"3\" in the **Source layer**. The **Carry over
unaffected zones** option is not selected, so \"Highways\" is not
carried over. The **Build text strings for legend** option is selected.

![](o367506.png){#f367506 .hgdalloutputslinkedgeomediatemplate
height="256" width="498" vspace="0" hspace="0" align="bottom"
border="0"}

[Recode](recode-details.htm "Recode"){#h367473 .jumptemplate
target="_self"}

####  {#section .heading4}
