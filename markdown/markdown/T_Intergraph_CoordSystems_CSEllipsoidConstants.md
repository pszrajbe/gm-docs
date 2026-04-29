::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CSEllipsoidConstants Enumeration                                    |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The **CSEllipsoidConstants** enumeration is used with the
[IGeogSpace](T_Intergraph_CoordSystems_IGeogSpace.htm) interface\'s
[EllipsoidValue](P_Intergraph_CoordSystems_IGeogSpace_EllipsoidValue.htm)
property and the
[IStandardMolodensky](T_Intergraph_CoordSystems_IStandardMolodensky.htm)
interface\'s
[ForwardInputSpaceEllipsoidValue](P_Intergraph_CoordSystems_IStandardMolodensky_ForwardInputSpaceEllipsoidValue.htm)
property as the list of available reference ellipsoids.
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
public enum CSEllipsoidConstants
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Enumeration CSEllipsoidConstants
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public enum class CSEllipsoidConstants
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type CSEllipsoidConstants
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
      Member name                                        Value   Description
  --- -------------------------------------------------- ------- ----------------------------------------------------------------------------------------------
      [cseUndefined]{.selflink}                          0       Undefined
      [cseGRS80]{.selflink}                              1       GRS 80
      [cseWGS72]{.selflink}                              2       WGS 72
      [cseAustralianNational]{.selflink}                 3       Australian National Spheroid
      [cseKrassovsky]{.selflink}                         4       Krassovsky 1940
      [cseInternational]{.selflink}                      5       International 1924
      [cseWGS66]{.selflink}                              6       WGS 66
      [cseClarke1880NGA]{.selflink}                      7       Clarke 1880 as defined by NGA TR8350.2; also referenced as \"Clarke 1880 (RGS)\"
      [cseClarke1866]{.selflink}                         8       Clarke 1866
      [cseHelmert1906]{.selflink}                        9       Helmert 1906
      [cseBessel1841]{.selflink}                         10      Bessel 1841
      [cseDanish]{.selflink}                             11      Danish
      [cseStruve]{.selflink}                             12      Struve
      [cseHough]{.selflink}                              13      Hough 1960
      [cseAiry1830]{.selflink}                           14      Airy 1830
      [cseEverest1830Adj1937]{.selflink}                 15      Everest 1830 (1937 Adjustment); also referenced as \"Everest (India 1830)\"
      [cseModAiry]{.selflink}                            16      Modified Airy; also referenced as \"Airy Modified 1849\"
      [cseEverestSingaporeAndWMalaysia1948]{.selflink}   17      Everest (Singapore and W. Malaysia 1948); also referenced as \"Everest 1830 Modified\"
      [cseFischer1960Mercury]{.selflink}                 18      Fischer 1960 (Mercury)
      [cseModFischer1960SA]{.selflink}                   19      Modified Fischer 1960 (South Asia)
      [cseFischer1968]{.selflink}                        20      Fischer 1968
      [cseUserDefined]{.selflink}                        21      User-defined
      [cseWGS84]{.selflink}                              22      WGS 84
      [cseIndoNational1974]{.selflink}                   23      Indonesian National 1974
      [cseWGS60]{.selflink}                              24      WGS 60
      [cseUnitSphere]{.selflink}                         25      Unit Sphere
      [cseEverestBruneiAndEMalaysia1967]{.selflink}      26      Everest (Brunei and E. Malaysia 1967); also referenced as \"Everest 1830 (1967 Definition)\"
      [cseEverest1830Def1956]{.selflink}                 27      Everest 1830 (1956 Definition); referenced as \"Everest (India 1956)\" by NGA
      [cseEverestWMalaysia1969]{.selflink}               28      Everest (W. Malaysia 1969); also referenced as \"Everest 1830 (RSO 1969)\"
      [cseBessel1841Namibia]{.selflink}                  29      Bessel 1841 (Namibia)
      [cseEverestPakistan]{.selflink}                    30      Everest (Pakistan)
      [cseClarke1880IGN]{.selflink}                      31      Clarke 1880 (IGN)
      [cseClarke1880Arc]{.selflink}                      32      Clarke 1880 (Arc)
      [cseClarke1880Benoit]{.selflink}                   33      Clarke 1880 (Benoit)
      [cseClarke1880SGA1922]{.selflink}                  34      Clarke 1880 (SGA 1922)
      [cseAvgTerrestrialSystem1977]{.selflink}           35      Average Terrestrial System 1977
      [cseModifiedBessel]{.selflink}                     36      Modified Bessel
      [cseClarke1858EPSG]{.selflink}                     37      Clarke 1858 as defined by EPSG Geodesy Parameters database
      [cseGEM10C]{.selflink}                             38      GEM 10C
      [cseGRS1967]{.selflink}                            39      GRS 1967
      [cseNWL10D]{.selflink}                             40      NWL 10D
      [cseNWL9D]{.selflink}                              41      NWL 9D
      [cseOSU86F]{.selflink}                             42      OSU86F
      [cseOSU91A]{.selflink}                             43      OSU91A
      [csePlessis1817]{.selflink}                        44      Plessis 1817
      [cseStruve1860]{.selflink}                         45      Struve 1860
      [cseWarOffice]{.selflink}                          46      War Office
      [cseClarke1880EPSG]{.selflink}                     47      Clarke 1880 as defined by EPSG Geodesy Parameters database
      [cseEverest1830Def1975]{.selflink}                 48      Everest 1830 (1975 Definition)
      [cseEverest1830IndianFeet1865]{.selflink}          49      Everest 1830 (1865 Indian Feet)
      [cseSouthAmerican1969]{.selflink}                  50      South American 1969
      [cseGRS1967Rounded]{.selflink}                     51      GRS 1967, 1/f rounded to two decimals
      [cseEverest1830Def1962]{.selflink}                 52      Everest 1830 (1962 Definition)
:::
:::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
The definitions of these ellipsoids come primarily from two sources:
National Geospatial-Intelligence Agency (NGA) Standardization Document
STND.0036_1.0.0_WGS84 (July 2014) and the EPSG Geodetic Parameter
Dataset, version 10.081 (January 2023), published by the Geodesy
Subcommittee of the Geomatics Committee of the International Association
of Oil and Gas Producers (OGP). Where conflicts between these two
sources exist, both definitions are provided and the names indicate the
source.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID4RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

:::: {#ID4RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
