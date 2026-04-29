::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LST4458D543_0}
  ICoordSystem[]{#LST4458D543_1}
  BaseStorageType Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the base storage bond to a specified reference space.
This defines what in general use may be considered the overall type of
the coordinate system.
:::

**Namespace:**
 [Intergraph.CoordSystems](N_Intergraph_CoordSystems.htm)\
**Assembly:**  Intergraph.CoordSystems (in Intergraph.CoordSystems.dll)
Version: 16.8

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID1RBToggle
.collapseToggle}Syntax]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID1RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID1RB', event)"
tabindex="0"}
:::

:::::::::::::::: {#ID1RBSection .collapsibleSection}
::::::::::::::: codeSnippetContainer
::::::: codeSnippetContainerTabs
::: {#ID0EDCA_tab1 .codeSnippetContainerTab}
[C#](#){onclick="javascript:ChangeTab('ID0EDCA','cs','1','4');return false;"}
:::

::: {#ID0EDCA_tab2 .codeSnippetContainerTab}
[VB](#){onclick="javascript:ChangeTab('ID0EDCA','vb','2','4');return false;"}
:::

::: {#ID0EDCA_tab3 .codeSnippetContainerTab}
[C++](#){onclick="javascript:ChangeTab('ID0EDCA','cpp','3','4');return false;"}
:::

::: {#ID0EDCA_tab4 .codeSnippetContainerTab}
[F#](#){onclick="javascript:ChangeTab('ID0EDCA','fs','4','4');return false;"}
:::
:::::::

::::::::: codeSnippetContainerCodeContainer
:::: codeSnippetToolBar
::: codeSnippetToolBarText
[Copy](# "Copy"){#ID0EDCA_copyCode .copyCodeSnippet
onclick="javascript:CopyToClipboard('ID0EDCA');return false;"}
:::
::::

::: {#ID0EDCA_code_Div1 .codeSnippetContainerCode style="display: block"}
``` {xml:space="preserve"}
CSBaseStorageConstants ICoordSystem.BaseStorageType { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property BaseStorageType As CSBaseStorageConstants
    Implements ICoordSystem.BaseStorageType
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property CSBaseStorageConstants BaseStorageType {
    CSBaseStorageConstants get () sealed = ICoordSystem::BaseStorageType::get;
    void set (CSBaseStorageConstants value) sealed = ICoordSystem::BaseStorageType::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract BaseStorageType : CSBaseStorageConstants with get, set
private override BaseStorageType : CSBaseStorageConstants with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSBaseStorageConstants](T_Intergraph_CoordSystems_CSBaseStorageConstants.htm)

#### Implements {#implements .subHeading}

[ICoordSystem[]{#LST4458D543_2}](P_Intergraph_CoordSystems_ICoordSystem_BaseStorageType.htm)

BaseStorageType\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The base storage can be one of three types as follows:

- Geocentric - The cartesian system with origin at the earth\'s center.
  The X axis increases in magnitude going through the intersection of
  the Greenwich prime meridian and equator. The Y axis increases in
  magnitude going through the intersection of the 90 degrees East
  meridian and equator. The Z axis coincides with the earth\'s
  rotational axis and increases in magnitude towards the North Pole.
- Geographic - The system of longitude, latitude, height. Longitude is
  the angular measure with respect to the chosen prime meridian; it
  increases in magnitude towards the East. Latitude is the angular
  measure with respect to the equator; it increases in magnitude towards
  the North. Height or elevation is measured with respect to either the
  surface of the reference ellipsoid or some other established vertical
  reference (such as a geoid model or leveling network), depending upon
  the vertical datum. Elevation increases in magnitude towards Up.
- Projected - A system referencing a chosen 2-D projection plane plus
  height. The X direction increases in magnitude towards the East, the Y
  direction increases in magnitude towards the North, and height or
  elevation increases in magnitude towards Up. Height is measured with
  respect to either the surface of the reference ellipsoid or some other
  established vertical reference (such as a geoid model or leveling
  network), depending upon the vertical datum.

Deviations from right-handedness for presentation purposes are handled
by the
[IUnitAndFormatSpec](T_Intergraph_CoordSystems_IUnitAndFormatSpec.htm)
interface. Deviations from right-handedness in the data storage are
handled by the
[StorageToCompMatrix](P_Intergraph_CoordSystems_ICoordSystem_StorageToCompMatrix.htm).

Changing the value of the **BaseStorageType** resets the coordinate
system\'s storage resolution and storage center parameters. If the
**BaseStorageType** is specified as either the projected or geocentric
storage type the horizontal resolution is set to 1 meter. If the
**BaseStorageType** is specified as the geographic storage type the
horizontal resolution is set to 1 degree. For all storage types the
vertical resolution is set to 1 meter and the storage center to (0, 0,
0).

If the **BaseStorageType** is specified as the geographic storage type
the projection algorithm and parameters of the associated
[IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) interface are
set automatically to implement a simple cylindrical projection. This
produces appropriate paper reference space points.

If the **BaseStorageType** is specified as the geocentric storage type
the projection algorithm and parameters of the associated
[IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) interface are
set automatically to implement a local space rectangular projection
having a latitude of origin at the North Pole, a longitude of origin of
0 degrees, and an X-axis azimuth angle of 180 degrees. This produces
appropriate paper reference space points.

Also, when the **BaseStorageType** is specified as the geocentric
storage type the
[VerticalDatumValue](P_Intergraph_CoordSystems_IGeogSpace_VerticalDatumValue.htm)
property of the [IGeogSpace](T_Intergraph_CoordSystems_IGeogSpace.htm)
interface accessed from the coordinate system\'s
[IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) interface
will be set to specify that the reference ellipsoid is the basis for
height values, for point transformation purposes.

Changing this property after coordinate data has been collected for
persistent storage invalidates subsequent coordinate system operations
and many operations dependent on the coordinate system (such as
measurement).
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[CoordSystem Class](T_Intergraph_CoordSystems_CoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST4458D543_3}](P_Intergraph_CoordSystems_ICoordSystem_LonNormStorageOption.htm)

LonNormStorageOption
:::

::: seeAlsoStyle
[IGeogSpace[]{#LST4458D543_4}](P_Intergraph_CoordSystems_IGeogSpace_VerticalDatumValue.htm)

VerticalDatumValue
:::

::: seeAlsoStyle
[IGeogSpace[]{#LST4458D543_5}](P_Intergraph_CoordSystems_IGeogSpace_VerticalDatumString.htm)

VerticalDatumString
:::
::::::::
::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
