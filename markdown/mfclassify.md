### MFClassify Object (Keigan Grid) {#t381955 .heading3}

The MFClassify object creates a new map by using a maximum likelihood
classification algorithm to classify multi-spectral or multivariate data
from one to five input maps, based on the class type and locations
defined by a training map. The operation produces an output map in which
the value of each cell indicates the class most likely to be present
there.

The training map consists of polygons with values that uniquely identify
the classes to be identified (for example, types of vegetation). The
polygons should not contain any cells not of the specific class, or any
cells located at class boundaries and should have locations that are
representative of the locations of the classes. When possible, it is
best to have a number of polygons of a few cells each, widely dispersed
over the study area, for each class. The values of the training polygons
must be different than the data values of the input maps.

The training map and all input maps must have the same coverage, cell
resolution, and orientation.

A cell with data value \"[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"}\" in any of the input maps will
result in the corresponding cell in the output map having value
\"Void.\" The class polygons of the training map should not correspond
to \"Void\" cells in any of the input maps.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

To execute the Classify operation, the
[SourceMaps](sourcemaps_kg_operationlibs_mfclassifyobject_p.htm "SourceMaps Property (MFClassify - Keigan Grid)"){#h385051
.jumptemplate target="_self"} and
[TrainingMap](trainingmap.htm "TrainingMap Property (MFClassify - Keigan Grid)"){#h385052
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35266858 .heading2 fragmentid="900"}

- [[ProgressIndicator](progressindicator_kg_operationlibs_mfclassifyobject_p.htm "ProgressIndicator Property (MFClassify - Keigan Grid)"){#h385053
  .jumptemplate target="_self"}]{#p35266859}
- [[ResultMap](resultmap_kg_operationlibs_mfclassifyobject_p.htm "ResultMap Property (MFClassify)"){#h385054
  .jumptemplate target="_self"}]{#p35266860}
- [[SourceMaps](sourcemaps_kg_operationlibs_mfclassifyobject_p.htm "SourceMaps Property (MFClassify - Keigan Grid)"){#h385051_2
  .jumptemplate target="_self"}]{#p35266861}
- [[TrainingMap](trainingmap.htm "TrainingMap Property (MFClassify - Keigan Grid)"){#h385052_2
  .jumptemplate target="_self"}]{#p35266862}

The properties of the MFClassify object provide the following
information and controls:

- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35266864}
- [Define the output map.]{#p35266865}
- [Specify the input maps.]{#p35266866}
- [Define typical locations and spectral or variable characteristics of
  the classes being identified.]{#p35266867}

## Methods {#p35266868 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfclassifyobject_m.htm "Execute Method (MFClassify - Keigan Grid)"){#h385055
  .jumptemplate target="_self"}]{#p35266869}

The Execute methods results in a new map being created according to the
properties of the MFClassify object.

## Remarks {#p35266871 .heading2 fragmentid="146480"}

The Classify operation is used to classify multi-spectral data and
identify features such as land use, vegetation types, or geologic
terrain.\
Sample Form Layout and Code

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of MFcom and it demonstrates some of the
capabilities of MFcom. Refer to the MFcontainer project for a
comprehensive example implementation of the MFClassify object.

This form is an example interface for the object

![MFClassify](389456.gif){#f389456 .embeddedgiffiletemplate height="328"
width="399" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfclassifyobject_m.htm "Execute Method (MFClassify - Keigan Grid)"){#h385055_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35266877 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35266878 .preformatted-small fragmentid="1366750"}
'cboMap is a control array of combo boxes populated with map names from the maplayers object
```

``` {#p35266879 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35266880 .preformatted-small fragmentid="1366751"}
'setup variables
```

``` {#p35266881 .preformatted-small fragmentid="1366752"}
Dim count As Integer
```

``` {#p35266882 .preformatted-small fragmentid="1366753"}
Dim mapNum As Long
```

``` {#p35266883 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35266884 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35266885 .preformatted-small fragmentid="1366755"}
Dim opClassify As MFClassify
```

``` {#p35266886 .preformatted-small fragmentid="1366756"}
Set opClassify = New MFClassify
```

``` {#p35266887 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35266888 .preformatted-small fragmentid="1366757"}
'Set the Training map for the operation
```

``` {#p35266889 .preformatted-small fragmentid="1366758"}
Set opClassify.TrainingMap = m_MapLayers.Item(cboTraining.ListIndex + 1).Map
```

``` {#p35266890 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35266891 .preformatted-small fragmentid="1366759"}
'Add the first spectral band map
```

``` {#p35266892 .preformatted-small fragmentid="1366760"}
opClassify.SourceMaps.Add m_MapLayers.Item(cboMap(1).ListIndex + 1).Map
```

``` {#p35266893 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35266894 .preformatted-small fragmentid="1366761"}
'Loop through combo boxes and add any maps not labeled "(none)"
```

``` {#p35266895 .preformatted-small fragmentid="1366762"}
For count = 2 To 5
```

``` {#p35266896 .preformatted-small fragmentid="1366763"}
  If Not cboMap(count).Text = "(none)" Then 'Ignore unselected maps
```

``` {#p35266897 .preformatted-small fragmentid="1366764"}
    opClassify.SourceMaps.Add m_MapLayers.Item(cboMap(count).ListIndex).Map  
```

``` {#p35266898 .preformatted-small fragmentid="478863"}
  End If
```

``` {#p35266899 .preformatted-small fragmentid="1366765"}
Next count
```

``` {#p35266900 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35266901 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35266902 .preformatted-small fragmentid="1366767"}
opClassify.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
