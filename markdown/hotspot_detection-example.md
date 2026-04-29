##### Hotspot Detection Example {#t367078 .heading5}

#### Using the Hotspot Command to Identify High-Crash Locations {#using-the-hotspot-command-to-identify-high-crash-locations .heading4}

A transportation department wants to reduce the high-crash locations
within a city. To accomplish this, they need to determine the high-crash
locations, and then use this information to target and deploy
remediation efforts.

1.  Use the **[Density](density-details.htm "Density"){#h367451
    .jumptemplate target="_self"}** **Interpolation** command in Grid
    Analysis to create a statistical surface of high-crash locations by
    kilometer squared.

    ![](o367490.png){#f367490 .hgdalloutputslinkedgeomediatemplate
    height="286" width="522" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Invoke the **Hotspot Detection** command.

3.  Set the **Isopleth map** drop-down list to the high-crash location
    per kilometer squared.

4.  Set the **Multiple of mean** drop-down list to 5.

5.  Leave the **Weight** attribute drop-down list alone (i.e. \<None\>).

6.  Leave the rest of the options as defaults.

7.  Click **OK** to execute the command.

8.  When the command completes, move the resulting legend entry to the
    bottom of the legend.

    ![](o367491.png){#f367491 .hgdalloutputslinkedgeomediatemplate
    height="285" width="523" vspace="0" hspace="0" align="bottom"
    border="0"}
