##### Inflection/Angle Example {#t367298 .heading5}

The **Inflection/Angle** command can be used to create ridge and channel
grid layers. Ridges delineate boundaries for drainage and other
movements. Channels act as conduits for movement. Ridges and channels
can be used to predict paths of human activity, animal migrations, and
flows of fluids and gases.

The **Inflection/Angle** command can be used as a unidirectional edge
detector that filters out edges in directions perpendicular to the
direction option specified in the **Inflection/Angle** dialog box. Edges
appear as peaks. For example, to filter out east-west roads in a road
network grid layer, execute the **Inflection/Angle** command with the
options **Direction: North** and **Return: Profile index** selected.

### Using Inflection/Angle to Determine the Cross-Sectional Shape of a Surface {#using-inflectionangle-to-determine-the-cross-sectional-shape-of-a-surface .heading3}

This **Source layer** is a DEM of terrain that gently slopes southwest.
The moraines in the area are subtle low-relief features at this scale of
the DEM. **Inflection/Angle** is used to identify the slopes running
opposite to the regional slopes. These faces are the backs of the
moraines.

![](o367929.png){#f367929 .hgdalloutputslinkedgeomediatemplate
height="346" width="362" vspace="0" hspace="0" align="bottom"
border="0"}

**Inflection/Angle** divides the terrain according to the east-west
slopes. In the **Result layer**, the regional slope (values \"1\" to
\"4\") is upward to the east. Flat areas, including moraine tops, are
assigned the values \"5\" and \"6\". River channels are assigned the
value \"7\". The eastern flanks of the moraines, with values \"8\" and
\"9\", can be discriminated from the regional slope by their upward
trend to the west.

![](o367930.png){#f367930 .hgdalloutputslinkedgeomediatemplate
height="353" width="463" vspace="0" hspace="0" align="bottom"
border="0"}

The **[Group](group-details.htm "Group"){#h367485 .jumptemplate
target="_self"}** command is used to organize cell values into
meaningful groups. Descriptive text labels have been added manually.

![](o367931.png){#f367931 .hgdalloutputslinkedgeomediatemplate
height="356" width="471" vspace="0" hspace="0" align="bottom"
border="0"}

[Inflection/Angle](inflection_angle-details.htm "Inflection/Angle"){#h367579
.jumptemplate target="_self"}

[Inflection/Angle
Troubleshooting](inflection_angle-errors.htm "Inflection/Angle Troubleshooting"){#h367928
.jumptemplate target="_self"}

####  {#section .heading4}
