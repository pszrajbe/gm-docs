::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  IProjSpace[]{#LST3EB16F9A_0}
  ZoneString Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the zone projection parameter using a formatted string.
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
string ZoneString { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Property ZoneString As String
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
property String^ ZoneString {
    String^ get ();
    void set (String^ value);
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
abstract ZoneString : string with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [String](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::: {#ID2RBSection .collapsibleSection}
The **ZoneString** property can be set or referenced only if the zone
parameter is a valid parameter of the currently assigned projection
algorithm. Referencing or attempting to set this property for
non-applicable projection algorithms results in an error. The zone
parameter is applicable when the projection algorithm is defined as one
of the following:

::: tableSection
  ------------------------------------
  ARC
  Gauss-Boaga
  Gauss Conformal
  Gauss-Kruger (3-degree)
  Gauss-Kruger (6-degree)
  HR_HDKS
  Japan Plane Rectangular (JGD2000)
  Japan Plane Rectangular (Tokyo)
  KKJ
  RT 90
  State Plane Coordinate System 1927
  State Plane Coordinate System 1983
  SWEREF 99
  Universal Transverse Mercator
  UTM with Easting Zone Prefix
  ------------------------------------
:::

Many projection algorithms for which the zone parameter is a valid
parameter accept non-decimal positive numeric strings. Exceptions are
noted below.

For the Gauss-Boaga, Gauss Conformal, Gauss-Kruger, HR_HDKS, Japan Plane
Rectangular, KKJ, and Universal Transverse Mercator projections the zone
string is numeric. For the two State Plane Coordinate Systems the string
is a zone name from a standard list of State Plane zone name strings.
For the SWEREF 99 system the string \"TM\" indicates the zone used for
the entire nation of Sweden while all other zones use \"dd mm\" where dd
and mm indicate two-digit degrees and minutes indicating the central
meridian of the zone. For the RT 90 system the string is the number of
gon (grad) west or east of Stockholm for the zone\'s central meridian,
with west represented by \"V\" and east by \"O\". For the ARC system the
string begins with a zone character (1-9, A-H, J) followed by either an
indication of North or South Pole for zones 9 or J or by an indication
of the latitude range for the remaining (non-polar) zones.

Changing the **ZoneString** property value automatically changes the
[ZoneValue](P_Intergraph_CoordSystems_IProjSpace_ZoneValue.htm) property
value. Depending on the currently assigned projection algorithm,
changing the **ZoneString** property value may change additional
property values.

The
[ProjAlgorithmValue](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmValue.htm)
or
[ProjAlgorithmString](P_Intergraph_CoordSystems_IProjSpace_ProjAlgorithmString.htm)
property automatically sets the **ZoneString** property to a predefined
default value when the algorithm is set to a value for which the zone is
a valid parameter. Therefore, resetting either of these projection
algorithm properties after changing the **ZoneString** property value
resets the **ZoneString** property to its predefined value.

Setting the projection algorithm to Gauss-Kruger (3-degree) sets the
zone string to \"0\". Setting the projection algorithm to Universal
Transverse Mercator sets the zone string to \"15\". Setting the
projection algorithm to UTM with Easting Zone Prefix sets the zone
string to \"32\". Setting the projection algorithm to either State Plane
system sets the zone string to \"Alabama East\". Setting the projection
algorithm to Gauss-Boaga, Gauss Conformal, Gauss-Kruger (6-degree), or
Japan Plane Rectangular sets the zone string to \"1\". Setting the
projection algorithm to KKJ sets the zone string to \"3\". Setting the
projection algorithm to HR_HDKS sets the zone string to \"16.5\".
Setting the projection algorithm to SWEREF 99 sets the zone string to
\"TM\". Setting the projection algorithm to ARC sets the zone string to
\"1 (0 deg to 32 deg N)\".
::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IProjSpace Interface](T_Intergraph_CoordSystems_IProjSpace.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IProjSpace[]{#LST3EB16F9A_1}](P_Intergraph_CoordSystems_IProjSpace_ZoneValue.htm)

ZoneValue
:::
::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
