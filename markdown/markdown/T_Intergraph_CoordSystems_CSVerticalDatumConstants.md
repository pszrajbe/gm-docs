::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CSVerticalDatumConstants Enumeration                                |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The **CSVerticalDatumConstants** enumeration is used with the
[IGeogSpace](T_Intergraph_CoordSystems_IGeogSpace.htm) interface\'s
[VerticalDatumValue](P_Intergraph_CoordSystems_IGeogSpace_VerticalDatumValue.htm)
property and the
[IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm)
interface\'s
[ForwardInputSpaceVerticalDatumVal](P_Intergraph_CoordSystems_IDatumTransformation_ForwardInputSpaceVerticalDatumVal.htm)
and
[ForwardOutputSpaceVerticalDatumVal](P_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceVerticalDatumVal.htm)
properties as the list of available vertical datums.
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
public enum CSVerticalDatumConstants
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Enumeration CSVerticalDatumConstants
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public enum class CSVerticalDatumConstants
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type CSVerticalDatumConstants
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

::::: {#enumerationSection}
::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Members]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
      Member name                       Value   Description
  --- --------------------------------- ------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
      [csvdUserDefined]{.selflink}      0       User-defined. Implies orthometric vertical reference.
      [csvdNGVD29]{.selflink}           1       National Geodetic Vertical Datum 1929. Implies orthometric vertical reference.
      [csvdNAVD88]{.selflink}           2       North American Vertical Datum 1988. Implies orthometric vertical reference.
      [csvdAHD]{.selflink}              3       Australian Height Datum. Implies orthometric vertical reference. With the advent of AusGeoid2020 may now reference both Mainland and Tasmania.
      [csvdIGLD55]{.selflink}           4       International Great Lakes 1955. Implies orthometric vertical reference.
      [csvdONTGL]{.selflink}            5       Ordnance Newlyn Third Geodetic Leveling. Implies orthometric vertical reference.
      [csvdTsingtao]{.selflink}         6       Tsingtao. Implies orthometric vertical reference.
      [csvdUELN55]{.selflink}           7       United European Leveling Network 1955. Implies orthometric vertical reference.
      [csvdUELN73]{.selflink}           8       United European Leveling Network 1973. Implies orthometric vertical reference.
      [csvdUELN7381]{.selflink}         9       United European Leveling Network 1973-1981. Implies orthometric vertical reference.
      [csvdCVR28]{.selflink}            10      Canadian Vertical Reference 1928. Implies orthometric vertical reference.
      [csvdUELN9598]{.selflink}         11      United European Leveling Network 1995-1998. Implies orthometric vertical reference.
      [csvdIGLD85]{.selflink}           12      International Great Lakes 1985. Implies orthometric vertical reference.
      [csvdUnspecified]{.selflink}      14      Unspecified. Implies unspecified vertical reference.
      [csvdEllipsoid]{.selflink}        101     Ellipsoid. Implies geometric vertical reference.
      [csvdEGM]{.selflink}              102     NGA Earth Gravitational Model 1996. Implies orthometric vertical reference.
      [csvdNGSGravimetric]{.selflink}   103     NGS Gravimetric Geoid. Currently USGG 2012. Implies orthometric vertical reference.
      [csvdNZVD2009]{.selflink}         104     New Zealand Vertical Datum 2009. This official release of the New Zealand Vertical Datum references the New Zealand Geoid 2009 (NZGeoid09). Implies orthometric vertical reference.
      [csvdBrazilImbituba]{.selflink}   105     Brazilian Vertical Datum (Imbituba). Implies orthometric vertical reference.
      [csvdDHHN92]{.selflink}           106     Deutsches Haupthöhennetz 1992 (DHHN92). Implies orthometric vertical reference.
      [csvdRH00]{.selflink}             107     RH 00 (Sweden). Implies orthometric vertical reference.
      [csvdRH70]{.selflink}             108     RH 70 (Sweden). Implies orthometric vertical reference.
      [csvdRH2000]{.selflink}           109     RH 2000 (Sweden). Implies orthometric vertical reference.
      [csvdEVRF2000]{.selflink}         110     European Vertical Reference Frame 2000. Implies orthometric vertical reference.
      [csvdEVRF2007]{.selflink}         111     European Vertical Reference Frame 2007. Implies orthometric vertical reference.
      [csvdJSLD1949]{.selflink}         112     Japanese Standard Leveling Datum 1949. Implies orthometric vertical reference.
      [csvdAlicante]{.selflink}         113     Alicante (Spain). Implies orthometric vertical reference.
      [csvdCascais]{.selflink}          114     Cascais (Portugal). Implies orthometric vertical reference.
      [csvdRCJubailLocal]{.selflink}    115     RCJubailLocal. Implies RC Jubail Local vertical reference, which is treated as orthometric.
      [csvdEGM2008]{.selflink}          116     NGA Earth Gravitational Model 2008. Implies orthometric vertical reference.
      [csvdDHHN2016]{.selflink}         117     Deutsches Haupthöhennetz 2016 (DHHN16). Implies orthometric vertical reference.
:::
:::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

:::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
:::::::::::::::::::::::::
::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
