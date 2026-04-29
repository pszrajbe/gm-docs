::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CSMultipleRegressionModelConstants Enumeration                      |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The **CSMultipleRegressionModelConstants** enumeration is used with the
[IMultipleRegression](T_Intergraph_CoordSystems_IMultipleRegression.htm)
interface\'s
[ModelTypeValue](P_Intergraph_CoordSystems_IMultipleRegression_ModelTypeValue.htm)
property as the list of preset multiple regression models available for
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
public enum CSMultipleRegressionModelConstants
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Enumeration CSMultipleRegressionModelConstants
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public enum class CSMultipleRegressionModelConstants
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type CSMultipleRegressionModelConstants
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
      Member name                                            Value   Description
  --- ------------------------------------------------------ ------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
      [csmrmUndefined]{.selflink}                            0       Undefined
      [csmrmNorthAmericanDatum1927lower48]{.selflink}        1       Forward transformation is from North American Datum 1927 to WGS 84 within the conterminous 48 states of the United States
      [csmrmNorthAmericanDatum1927Alaska]{.selflink}         2       Forward transformation is from North American Datum 1927 to WGS 84 within Alaska
      [csmrmNorthAmericanDatum1927Canada]{.selflink}         3       Forward transformation is from North American Datum 1927 to WGS 84 within the contiguous continental land areas of Canada
      [csmrmProvisionalSouthAmericanDatum]{.selflink}        4       Forward transformation is from Provisional South American Datum to WGS 84
      [csmrmSouthAmericanDatum1969]{.selflink}               5       Forward transformation is from South American Datum 1969 to WGS 84 within the contiguous continental land areas of South America
      [csmrmAustralianGeodeticDatum1966]{.selflink}          6       Forward transformation is from Australian Geodetic 1966 datum to WGS 84 within the Australian mainland
      [csmrmAustralianGeodeticDatum1984]{.selflink}          7       Forward transformation is from Australian Geodetic 1984 datum to WGS 84 within the Australian mainland
      [csmrmEuropeanDatum1950Western]{.selflink}             8       Forward transformation is from European 1950 datum to WGS 84 within Austria, Denmark, France, the former West Germany (prior to 1990 re-unification), The Netherlands, and Switzerland
      [csmrmAdindanDatumEthiopiaSudan]{.selflink}            9       Forward transformation is from Adindan datum to WGS 84 within Ethiopia and Sudan
      [csmrmArcDatum1950SouthCentralAfrica]{.selflink}       10      Forward transformation is from Arc 1950 datum to WGS 84 within South-central Africa
      [csmrmArcDatum1960KenyaTanzania]{.selflink}            11      Forward transformation is from Arc 1960 datum to WGS 84 within Kenya and Tanzania
      [csmrmBellevueDatumEfateErromangaIs]{.selflink}        12      Forward transformation is from Bellevue (IGN) datum to WGS 84 within Efate and Erromanga Islands
      [csmrmBermudaDatum1957]{.selflink}                     13      Forward transformation is from Bermuda 1957 datum to WGS 84
      [csmrmBogotaObservatoryDatumColombia]{.selflink}       14      Forward transformation is from Bogota Observatory datum to WGS 84 within Colombia
      [csmrmCampoInchauspeDatumArgentina]{.selflink}         15      Forward transformation is from Campo Inchauspe datum to WGS 84 within the continental land areas of Argentina
      [csmrmCantonAstroDatum1966PhoenixIs]{.selflink}        16      Forward transformation is from Canton Astro 1966 datum to WGS 84 within the Phoenix Islands
      [csmrmCapeDatumSouthAfrica]{.selflink}                 17      Forward transformation is from Cape datum to WGS 84 within South Africa
      [csmrmCapeCanaveralDatumFloridaBahamas]{.selflink}     18      Forward transformation is from Cape Canaveral datum to WGS 84 within Florida and the Bahamas
      [csmrmCarthageDatumTunisia]{.selflink}                 19      Forward transformation is from Carthage datum to WGS 84 within Tunisia
      [csmrmChathamDatum1971ChathamIs]{.selflink}            20      Forward transformation is from Chatham Island Astro 1971 datum to WGS 84 within Chatham Island
      [csmrmChuaAstroDatumParaguay]{.selflink}               21      Forward transformation is from Chua Astro datum to WGS 84 within Paraguay
      [csmrmCorregoAlegreDatumBrazil]{.selflink}             22      Forward transformation is from Corrego Alegre datum to WGS 84 within the continental land areas of Brazil
      [csmrmDjakartaDatumSumatra]{.selflink}                 23      Forward transformation is from Djakarta (Batavia) datum to WGS 84 within Sumatra
      [csmrmEuropean1950Cyprus]{.selflink}                   24      Forward transformation is from European 1950 datum to WGS 84 within Cyprus
      [csmrmEuropean1950Egypt]{.selflink}                    25      Forward transformation is from European 1950 datum to WGS 84 within Egypt
      [csmrmEuropean1950Iran]{.selflink}                     26      Forward transformation is from European 1950 datum to WGS 84 within Iran
      [csmrmGeodeticDatum1949NewZealand]{.selflink}          27      Forward transformation is from Geodetic Datum 1949 to WGS 84 within New Zealand
      [csmrmGuamDatum1963]{.selflink}                        28      Forward transformation is from Guam 1963 datum to WGS 84
      [csmrmHjorseyDatum1955Iceland]{.selflink}              29      Forward transformation is from Hjorsey 1955 datum to WGS 84 within Iceland
      [csmrmIndianDatumThailandVietnam]{.selflink}           30      Forward transformation is from Indian datum to WGS 84 within Thailand and Vietnam
      [csmrmIrelandDatum1965]{.selflink}                     31      Forward transformation is from Ireland 1965 datum to WGS 84
      [csmrmKandawalaDatumSriLanka]{.selflink}               32      Forward transformation is from Kandawala datum to WGS 84 within Sri Lanka
      [csmrmKertauDatum1948WestMalaysiaSing]{.selflink}      33      Forward transformation is from Kertau 1948 datum to WGS 84 within West Malaysia and Singapore
      [csmrmLiberiaDatum1964]{.selflink}                     34      Forward transformation is from Liberia 1964 datum to WGS 84
      [csmrmLuzonDatumPhilippines]{.selflink}                35      Forward transformation is from Luzon datum to WGS 84 within the Philippines
      [csmrmMerchichDatumMorocco]{.selflink}                 36      Forward transformation is from Merchich datum to WGS 84 within Morocco
      [csmrmMinnaDatumNigeria]{.selflink}                    37      Forward transformation is from Minna datum to WGS 84 within Nigeria
      [csmrmNahrwanDatumMasirahUnitedArabEm]{.selflink}      38      Forward transformation is from Nahrwan datum to WGS 84 within Masirah and United Arab Emirates
      [csmrmEuropean1950UKIreland]{.selflink}                39      Forward transformation is from European 1950 datum to WGS 84 within the United Kingdom and Ireland
      [csmrmEuropean1950UnitedKingdomOnly]{.selflink}        40      Forward transformation is from European 1950 datum to WGS 84 within the United Kingdom (only)
      [csmrmNorthAmericanDatum1927Caribbean]{.selflink}      41      Forward transformation is from North American Datum 1927 to WGS 84 within the Caribbean
      [csmrmNorthAmericanDatum1927MexCAm]{.selflink}         42      Forward transformation is from North American Datum 1927 to WGS 84 within Mexico and Central America
      [csmrmOldEgyptianDatum]{.selflink}                     43      Forward transformation is from Old Egyptian datum to WGS 84
      [csmrmOldHawaiianDatum]{.selflink}                     44      Forward transformation is from Old Hawaiian datum to WGS 84
      [csmrmOmanDatum]{.selflink}                            45      Forward transformation is from Oman datum to WGS 84
      [csmrmOrdnanceSurveyOfGreatBritain1936]{.selflink}     46      Forward transformation is from Ordnance Survey of Great Britain 1936 datum to WGS 84
      [csmrmTokyoDatum]{.selflink}                           47      Forward transformation is from Tokyo datum to WGS 84
      [csmrmPuertoRicoDatumWithVirginIs]{.selflink}          48      Forward transformation is from Puerto Rico datum to WGS 84 within Puerto Rico and the Virgin Islands
      [csmrmQatarNationalDatum]{.selflink}                   49      Forward transformation is from Qatar National datum to WGS 84
      [csmrmSouthwestBaseDatumAzores]{.selflink}             50      Forward transformation is from Southwest Base datum to WGS 84 within the Azores
      [csmrmTimbalaiDatum1948Brunei]{.selflink}              51      Forward transformation is from Timbalai 1948 datum to WGS 84 within Brunei
      [csmrmWakeEniwetokDatum1960KwajaleinIs]{.selflink}     52      Forward transformation is from Wake-Eniwetok 1960 datum to WGS 84 within Kwajalein Island
      [csmrmZanderijDatumSuriname]{.selflink}                53      Forward transformation is from Zanderij datum to WGS 84 within Suriname
      [csmrmAdindanDatumMali]{.selflink}                     54      Forward transformation is from Adindan datum to WGS 84 within Mali
      [csmrmAdindanDatumSenegal]{.selflink}                  55      Forward transformation is from Adindan datum to WGS 84 within Senegal
      [csmrmAfgooyeDatumSomalia]{.selflink}                  56      Forward transformation is from AFG (Afgooye) datum to WGS 84 within Somalia
      [csmrmAinElAbd1970Bahrain]{.selflink}                  57      Forward transformation is from Ain el Abd 1970 datum to WGS 84 within Bahrain
      [csmrmAnna1Astro1965CocosIslands]{.selflink}           58      Forward transformation is from Anna 1 Astro 1965 datum to WGS 84 within the Cocos Islands
      [csmrmAscensionIsland1958]{.selflink}                  59      Forward transformation is from Ascension Island 1958 datum to WGS 84
      [csmrmAstroBeaconEIwoJimaIsland]{.selflink}            60      Forward transformation is from Astro Beacon \"E\" 1945 datum to WGS 84 within Iwo Jima Island
      [csmrmAstroB4SorolAtollTernIsland]{.selflink}          61      Forward transformation is from Astro B4 Sorol Atoll datum to WGS 84 within Tern Island
      [csmrmAstroDos71_4StHelenaIsland]{.selflink}           62      Forward transformation is from Astro DOS 71/4 datum to WGS 84 within Saint Helena Island
      [csmrmAstronomicStation1952MarcusIsland]{.selflink}    63      Forward transformation is from Astronomical Station 1952 datum to WGS 84 within Marcus Island
      [csmrmDOS1968GizoIsland]{.selflink}                    64      Forward transformation is from DOS 1968 datum to WGS 84 within Gizo Island
      [csmrmEasterIsland1967]{.selflink}                     65      Forward transformation is from Easter Island 1967 datum to WGS 84
      [csmrmEuropeanDatum1950Sardinia]{.selflink}            66      Forward transformation is from European 1950 datum to WGS 84 within Sardinia
      [csmrmEuropeanDatum1950Sicily]{.selflink}              67      Forward transformation is from European 1950 datum to WGS 84 within Sicily
      [csmrmGandajikaBaseRepublicOfMaldives]{.selflink}      68      Forward transformation is from Gandajika Base datum to WGS 84 within the Republic of Maldives
      [csmrmGUX1AstroGuadalcanal]{.selflink}                 69      Forward transformation is from GUX 1 Astro datum to WGS 84 within Guadalcanal
      [csmrmHongKong1963]{.selflink}                         70      Forward transformation is from Hong Kong 1963 datum to WGS 84
      [csmrmIndianDatumBangladeshIndiaNepal]{.selflink}      71      Forward transformation is from Indian datum to WGS 84 within Bangladesh, India, and Nepal
      [csmrmISTS073Astro1969DiegoGarcia]{.selflink}          72      Forward transformation is from ISTS 073 Astro 1969 datum to WGS 84 within Diego Garcia
      [csmrmJohnstonIsland1961]{.selflink}                   73      Forward transformation is from Johnston Island 1961 datum to WGS 84
      [csmrmKerguelenIsland]{.selflink}                      74      Forward transformation is from Kerguelen Island datum to WGS 84
      [csmrmLC5AstroCaymanBrac]{.selflink}                   75      Forward transformation is from L. C. 5 Astro datum to WGS 84 within Cayman Brac Island
      [csmrmLuzonMindanaoIsland]{.selflink}                  76      Forward transformation is from Luzon datum to WGS 84 within Mindanao Island
      [csmrmMahe1971MaheIsland]{.selflink}                   77      Forward transformation is from Mahe 1971 datum to WGS 84 within Mahe Island
      [csmrmMarcoAstroSalvageIslands]{.selflink}             78      Forward transformation is from Marco Astro datum to WGS 84 within the Salvage Islands
      [csmrmMassawaEritreaEthiopia]{.selflink}               79      Forward transformation is from Massawa datum to WGS 84 within Eritrea
      [csmrmMidwayAstro1961MidwayIsland]{.selflink}          80      Forward transformation is from Midway Astro 1961 datum to WGS 84 within the Midway Islands
      [csmrmNahrwanSaudiaArabia]{.selflink}                  81      Forward transformation is from Nahrwan datum to WGS 84 within Saudi Arabia
      [csmrmNaparimaBWITrinidadAndTobago]{.selflink}         82      Forward transformation is from Naparima, BWI datum to WGS 84 within Trinidad and Tobago
      [csmrmNorthAmerican1927Greenland]{.selflink}           83      Forward transformation is from North American Datum 1927 to WGS 84 within Greenland
      [csmrmObservatorio1966CorvoFloresIslands]{.selflink}   84      Forward transformation is from Observatorio 1966 datum to WGS 84 within Corvo and Flores Islands
      [csmrmPicoDeLasNievesCanaryIslands]{.selflink}         85      Forward transformation is from Pico de las Nieves datum to WGS 84 within the Canary Islands
      [csmrmPitcairnAstro1967PitcairnIsland]{.selflink}      86      Forward transformation is from Pitcairn Astro 1967 datum to WGS 84 within Pitcairn Island
      [csmrmProvisionalSouthChilean1963]{.selflink}          87      Forward transformation is from Provisional South Chilean 1963 datum to WGS 84
      [csmrmQornoqSouthGreenland]{.selflink}                 88      Forward transformation is from Qornoq datum to WGS 84 within South Greenland
      [csmrmReunionMascareneIslands]{.selflink}              89      Forward transformation is from Reunion datum to WGS 84 within the Mascarene Islands
      [csmrmRome1940SardiniaIsland]{.selflink}               90      Forward transformation is from Rome 1940 datum to WGS 84 within Sardinia Island
      [csmrmSantoDOSEspiritoSantoIsland]{.selflink}          91      Forward transformation is from Santo (DOS) datum to WGS 84 within Espirito Santo Island
      [csmrmSaoBrazSaoMiguelSantaMariaIs]{.selflink}         92      Forward transformation is from Sao Braz datum to WGS 84 within Sao Miguel and Santa Maria Islands
      [csmrmSapperHill1943EastFalklandIsland]{.selflink}     93      Forward transformation is from Sapper Hill 1943 datum to WGS 84 within East Falkland Island
      [csmrmSchwarzeckNamibia]{.selflink}                    94      Forward transformation is from Schwarzeck datum to WGS 84 within Namibia
      [csmrmSouthAsiaSingapore]{.selflink}                   95      Forward transformation is from South Asia datum to WGS 84 within Singapore
      [csmrmSoutheastBasePortoSantoMadeiraIs]{.selflink}     96      Forward transformation is from Southeast Base datum to WGS 84 within Porto Santo and Madeira Islands
      [csmrmTristanAstro1968TristanDaCunha]{.selflink}       97      Forward transformation is from Tristan Astro 1968 datum to WGS 84 within Tristan da Cunha
      [csmrmVitiLevu1916VitiLevuFiji]{.selflink}             98      Forward transformation is from Viti Levu 1916 datum to WGS 84 within Viti Levu Island (Fiji)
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
These models originated with the U.S. National Geospatial-Intelligence
Agency (NGA). Although all of the models originally defined by the NGA
are included here in order to support old data which uses them, users
should know that in the current revision of NGA Technical Report 8350.2
the NGA encourages the use of only certain models that are intended for
\"continental size\" datums. These approved models are:

- [csmrmNorthAmericanDatum1927lower48]{.code}
- [csmrmNorthAmericanDatum1927Canada]{.code}
- [csmrmSouthAmericanDatum1969]{.code}
- [csmrmAustralianGeodeticDatum1966]{.code}
- [csmrmAustralianGeodeticDatum1984]{.code}
- [csmrmEuropeanDatum1950Western]{.code}
- [csmrmCampoInchauspeDatumArgentina]{.code}
- [csmrmCorregoAlegreDatumBrazil]{.code}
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
