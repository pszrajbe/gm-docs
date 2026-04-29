::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CSComplexPolynomialModelConstants Enumeration                       |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The **CSComplexPolynomialModelConstants** enumeration is used with the
[IComplexPolynomial](T_Intergraph_CoordSystems_IComplexPolynomial.htm)
interface\'s
[ModelTypeValue](P_Intergraph_CoordSystems_IComplexPolynomial_ModelTypeValue.htm)
property as the list of preset complex polynomial models available for
specifying which particular model is used.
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
public enum CSComplexPolynomialModelConstants
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Enumeration CSComplexPolynomialModelConstants
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public enum class CSComplexPolynomialModelConstants
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type CSComplexPolynomialModelConstants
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
      Member name                                         Value   Description
  --- --------------------------------------------------- ------- -----------------------------------------------------------------------------------------------------------------------
      [cscpmUndefined]{.selflink}                         0       Model is undefined.
      [cscpmSwedishRT38ToUTMzone32]{.selflink}            1       Forward transformation is from local grid on Swedish RT38 datum to UTM zone 32 on European 1950 datum.
      [cscpmSwedishRT38ToUTMzone33]{.selflink}            2       Forward transformation is from local grid on Swedish RT38 datum to UTM zone 33 on European 1950 datum.
      [cscpmSwedishRT38ToUTMzone34]{.selflink}            3       Forward transformation is from local grid on Swedish RT38 datum to UTM zone 34 on European 1950 datum.
      [cscpmDenmarkJyllandToUTMzone32]{.selflink}         4       Forward transformation is from Danish Jylland grid to UTM zone 32 on European 1950 datum.
      [cscpmDenmarkSjaellandToUTMzone32]{.selflink}       5       Forward transformation is from Danish Sjaelland grid to UTM zone 32 on European 1950 datum.
      [cscpmDenmarkBornholmToUTMzone33]{.selflink}        6       Forward transformation is from Danish Bornholm grid to UTM zone 33 on European 1950 datum.
      [cscpmNZealandAmuriCircToNZMG]{.selflink}           7       Forward transformation is from New Zealand Amuri Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandBayOfPlentyCircToNZMG]{.selflink}     8       Forward transformation is from New Zealand Bay Of Plenty Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandBluffCircToNZMG]{.selflink}           9       Forward transformation is from New Zealand Bluff Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandBullerCircToNZMG]{.selflink}          10      Forward transformation is from New Zealand Buller Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandCollingwoodCircToNZMG]{.selflink}     11      Forward transformation is from New Zealand Collingwood Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandGawlerCircToNZMG]{.selflink}          12      Forward transformation is from New Zealand Gawler Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandGreyCircToNZMG]{.selflink}            13      Forward transformation is from New Zealand Grey Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandHawkesBayCircToNZMG]{.selflink}       14      Forward transformation is from New Zealand Hawkes Bay Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandHokitikaCircToNZMG]{.selflink}        15      Forward transformation is from New Zealand Hokitika Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandJacksonsBayCircToNZMG]{.selflink}     16      Forward transformation is from New Zealand Jacksons Bay Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandKarameaCircToNZMG]{.selflink}         17      Forward transformation is from New Zealand Karamea Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandLindisPeakCircToNZMG]{.selflink}      18      Forward transformation is from New Zealand Lindis Peak Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandMarlboroughCircToNZMG]{.selflink}     19      Forward transformation is from New Zealand Marlborough Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandMtEdenCircToNZMG]{.selflink}          20      Forward transformation is from New Zealand Mount Eden Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandMtNicholasCircToNZMG]{.selflink}      21      Forward transformation is from New Zealand Mount Nicholas Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandMtPleasantCircToNZMG]{.selflink}      22      Forward transformation is from New Zealand Mount Pleasant Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandMtYorkCircToNZMG]{.selflink}          23      Forward transformation is from New Zealand Mount York Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandNelsonCircToNZMG]{.selflink}          24      Forward transformation is from New Zealand Nelson Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandNorthIslandToNZMG]{.selflink}         25      Forward transformation is from New Zealand North Island National Grid to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandNorthTaieriCircToNZMG]{.selflink}     26      Forward transformation is from New Zealand North Taieri Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandObservationPtCircToNZMG]{.selflink}   27      Forward transformation is from New Zealand Observation Point Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandOkaritoCircToNZMG]{.selflink}         28      Forward transformation is from New Zealand Okarito Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandPovertyBayCircToNZMG]{.selflink}      29      Forward transformation is from New Zealand Poverty Bay Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandSouthIslandToNZMG]{.selflink}         30      Forward transformation is from New Zealand South Island National Grid to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandTaranakiCircToNZMG]{.selflink}        31      Forward transformation is from New Zealand Taranaki Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandTimaruCircToNZMG]{.selflink}          32      Forward transformation is from New Zealand Timaru Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandTuhirangiCircToNZMG]{.selflink}       33      Forward transformation is from New Zealand Tuhirangi Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandWairarapaCircToNZMG]{.selflink}       34      Forward transformation is from New Zealand Wairarapa Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandWanganuiCircToNZMG]{.selflink}        35      Forward transformation is from New Zealand Wanganui Circuit to New Zealand Map Grid on Geodetic Datum 1949.
      [cscpmNZealandWellingtonCircToNZMG]{.selflink}      36      Forward transformation is from New Zealand Wellington Circuit to New Zealand Map Grid on Geodetic Datum 1949.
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
