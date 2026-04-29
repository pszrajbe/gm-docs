##### MFScanStatistic Enumeration (Keigan Grid) {#t382414 .heading5}

The
[Statistic](statistic.htm "Statistic Property (MFScan - Keigan Grid)"){#h385725
.jumptemplate target="_self"} property of the
[MFScan](mfscan.htm "MFScan Object (Keigan Grid)"){#h384934
.jumptemplate target="_self"} object is of type MFScanStatistic. The
enumeration specifies the statistic to be computed.

*mfAverage*

Computes the average data value within the scanning window.

*mfDensity*

Counts the number of cells within the scanning window having
non-\"Void\" data values.

*mfDeviation*

Computes the average of the absolute values of the difference between
the data value of the center cell and the data values of all non-VOID
cells within the scanning window. That is,

![](385735.gif){#f385735 .embeddedgiffiletemplate height="124"
width="371" vspace="0" hspace="0" align="bottom" border="0"}

*mfDiversity*

Counts the number of different non-\"Void\" data values in the scanning
window.

*mfMajority*

Returns the data value that occurs most often within the scanning
window. If more than one value are \"tied\" for occurring most often, it
returns the largest of those values.

*mfMaximum*

Returns the largest data value occurring within the scanning window.

*mfMedian*

Returns the median data value occurring within the scanning window.

*mfMinimum*

Returns the smallest data value occurring within the scanning window.

*mfMinority*

Returns the data value that occurs least often within the scanning
window. If more than one value are \"tied\" for occurring least often,
it returns the largest of those values.

*mfScanPercentile*

The value below which a specified percentage of the values in the window
fall. This is given by the **Percentile** parameter, which can be
entered only when the **Percentile** statistic has been chosen.

*mfProportional*

Computes the percentage of cells in the scanning window that have data
value equal to that of the center cell. Unless the
[BeyondRadius](beyondradius.htm "BeyondRadius Property (MFScan - Keigan Grid)"){#h385728
.jumptemplate target="_self"} property is defined, the center cell is
included in the computation.

*mfScanStandardDeviation*

The standard deviation of the values in the window.

*mfSum*

Computes the sum of the data values of the cells within the scanning
window, without interpolation along the edges of the map.

*mfTotal*

Computes the sum of the data values of the cells within the scanning
window, with interpolation along the edges of the map.

*mfScanVariance*

The variance of the values in the window.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
