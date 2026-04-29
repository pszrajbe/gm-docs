::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CSGeodeticDatumConstants Enumeration                                |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The **CSGeodeticDatumConstants** enumeration is used with the
[IGeogSpace](T_Intergraph_CoordSystems_IGeogSpace.htm) interface\'s
[GeodeticDatumValue](P_Intergraph_CoordSystems_IGeogSpace_GeodeticDatumValue.htm)
property and the
[IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm)
interface\'s
[ForwardInputSpaceGeodeticDatumVal](P_Intergraph_CoordSystems_IDatumTransformation_ForwardInputSpaceGeodeticDatumVal.htm)
and
[ForwardOutputSpaceGeodeticDatumVal](P_Intergraph_CoordSystems_IDatumTransformation_ForwardOutputSpaceGeodeticDatumVal.htm)
properties as the list of available horizontal geodetic datums.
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
public enum CSGeodeticDatumConstants
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Enumeration CSGeodeticDatumConstants
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public enum class CSGeodeticDatumConstants
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type CSGeodeticDatumConstants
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
      Member name                                                   Value   Description
  --- ------------------------------------------------------------- ------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
      [csgdNamed]{.selflink}                                        -2      Named
      [csgdUndefined]{.selflink}                                    -1      Undefined
      [csgdUserDefined]{.selflink}                                  0       User-defined
      [csgdAFG]{.selflink}                                          1       AFG (Afgooye)
      [csgdAustralian1966]{.selflink}                               2       Australian Geodetic 1966
      [csgdAustralian1984]{.selflink}                               3       Australian Geodetic 1984
      [csgdEuropean1950]{.selflink}                                 4       European 1950
      [csgdEuropean1979]{.selflink}                                 5       European 1979
      [csgdGeodDatum1949]{.selflink}                                6       Geodetic Datum 1949
      [csgdIndian]{.selflink}                                       7       Indian
      [csgdIreland1965]{.selflink}                                  8       Ireland 1965
      [csgdNAD27]{.selflink}                                        9       North American 1927
      [csgdNAD83]{.selflink}                                        10      North American 1983
      [csgdOrdnanceSurveyGreatBritain]{.selflink}                   11      Ordnance Survey of Great Britain 1936
      [csgdPulkovo1942]{.selflink}                                  12      Pulkovo 1942
      [csgdQornoq]{.selflink}                                       13      Qornoq
      [csgdTokyo]{.selflink}                                        14      Tokyo
      [csgdWGS66]{.selflink}                                        15      WGS 66
      [csgdWGS72]{.selflink}                                        16      WGS 72
      [csgdWGS84]{.selflink}                                        17      WGS 84
      [csgdSAD1956]{.selflink}                                      18      South American 1956
      [csgdSAD1969]{.selflink}                                      19      South American 1969
      [csgdIndonesian1974]{.selflink}                               20      Indonesian 1974
      [csgdWGS60]{.selflink}                                        21      WGS 60
      [csgdTananObservatory1925]{.selflink}                         22      Tananarive Observatory 1925
      [csgdKertau1948]{.selflink}                                   23      Kertau 1948
      [csgdPotsdam]{.selflink}                                      24      Potsdam
      [csgdUSStandard]{.selflink}                                   25      United States Standard
      [csgdMGICS]{.selflink}                                        26      MGICS (equivalent to S-JTSK)
      [csgdGeocDatumOfAustralia94]{.selflink}                       27      Geocentric Datum of Australia 1994
      [csgdAgadez]{.selflink}                                       28      Agadez
      [csgdAmersfoort]{.selflink}                                   29      Amersfoort
      [csgdAncienneTriangFrancaise]{.selflink}                      30      Ancienne Triangulation Francaise (ATF)
      [csgdAratu]{.selflink}                                        31      Aratu
      [csgdAvgTerrestrialSystem1977]{.selflink}                     32      Average Terrestrial System 1977 (ATS77)
      [csgdBarbados]{.selflink}                                     33      Barbados
      [csgdBatavia]{.selflink}                                      34      Batavia
      [csgdBeduaram]{.selflink}                                     35      Beduaram
      [csgdBeijing1954]{.selflink}                                  36      Beijing 1954
      [csgdBern1898]{.selflink}                                     37      Bern 1898
      [csgdBern1938]{.selflink}                                     38      Bern 1938
      [csgdCamacupa]{.selflink}                                     39      Camacupa
      [csgdConakry1905]{.selflink}                                  40      Conakry 1905
      [csgdCotedIvoire]{.selflink}                                  41      Cote d'Ivoire
      [csgdDatum73]{.selflink}                                      42      Datum 73
      [csgdDealulPiscului1933]{.selflink}                           43      Dealul Piscului 1933
      [csgdDealulPiscului1970]{.selflink}                           44      Dealul Piscului 1970
      [csgdDeirezZor]{.selflink}                                    45      Deir ez Zor
      [csgdDeutscheHauptdreiecksnetz]{.selflink}                    46      Deutsche Hauptdreiecksnetz (DHDN)
      [csgdDouala]{.selflink}                                       47      Douala
      [csgdEuropean1987]{.selflink}                                 48      European 1987
      [csgdETRS89]{.selflink}                                       49      European Terrestrial Reference System 1989
      [csgdFahud]{.selflink}                                        50      Fahud
      [csgdGaroua]{.selflink}                                       51      Garoua
      [csgdGreek]{.selflink}                                        52      Greek
      [csgdGreekGRS1987]{.selflink}                                 53      Greek Geodetic Reference System 1987
      [csgdGuyaneFrancaise]{.selflink}                              54      Guyane Francaise
      [csgdHitoXVIII1963]{.selflink}                                55      Hito XVIII 1963
      [csgdHungarianDatum1972]{.selflink}                           56      Hungarian Datum 1972 (HD72)
      [csgdJamaica1875]{.selflink}                                  57      Jamaica 1875
      [csgdJamaica1969]{.selflink}                                  58      Jamaica 1969
      [csgdKalianpur1880]{.selflink}                                59      Kalianpur 1880
      [csgdKKJ]{.selflink}                                          60      Kartastokoordinaattijarjestelma (KKJ)
      [csgdKuwaitOilCompany]{.selflink}                             61      Kuwait Oil Company (KOC)
      [csgdKuwaitUtility]{.selflink}                                62      Kuwait Utility (KUDAMS)
      [csgdLaCanoa]{.selflink}                                      63      La Canoa
      [csgdLake]{.selflink}                                         64      Lake
      [csgdLisbon]{.selflink}                                       65      Lisbon
      [csgdLomaQuintana]{.selflink}                                 66      Loma Quintana
      [csgdLome]{.selflink}                                         67      Lome
      [csgdMakassar]{.selflink}                                     68      Makassar
      [csgdMalongo1987]{.selflink}                                  69      Malongo 1987
      [csgdManoca]{.selflink}                                       70      Manoca
      [csgdMhast]{.selflink}                                        71      Mhast
      [csgdMilitarGeogInstitut]{.selflink}                          72      Militar-Geographische Institut (MGI)
      [csgdMonteMario]{.selflink}                                   73      Monte Mario
      [csgdNationalGeodeticNetwork]{.selflink}                      74      National Geodetic Network (NGN)
      [csgdNGO1948]{.selflink}                                      75      NGO 1948
      [csgdNorddeGuerre]{.selflink}                                 76      Nord de Guerre
      [csgdNouvelleTriangFrancaise]{.selflink}                      77      Nouvelle Triangulation Francaise (NTF)
      [csgdNSWC9Z2]{.selflink}                                      78      NSWC 9Z-2
      [csgdOSSN1980]{.selflink}                                     79      OS (SN) 1980
      [csgdOSGB1970SN]{.selflink}                                   80      OSGB 1970 (SN)
      [csgdPadang1884]{.selflink}                                   81      Padang 1884
      [csgdPalestine1923]{.selflink}                                82      Palestine 1923
      [csgdPulkovo1995]{.selflink}                                  83      Pulkovo 1995
      [csgdQatar1948]{.selflink}                                    84      Qatar 1948
      [csgdReseauNationalBelge1950]{.selflink}                      85      Reseau National Belge 1950 (Belge 1950)
      [csgdReseauNationalBelge1972]{.selflink}                      86      Reseau National Belge 1972 (Belge 1972)
      [csgdSegora]{.selflink}                                       87      Segora
      [csgdSerindung]{.selflink}                                    88      Serindung
      [csgdSwedishRT38]{.selflink}                                  89      Stockholm 1938 (RT38)
      [csgdSudan]{.selflink}                                        90      Sudan
      [csgdTM65]{.selflink}                                         91      TM65
      [csgdTM75]{.selflink}                                         92      TM75
      [csgdTrinidad1903]{.selflink}                                 93      Trinidad 1903
      [csgdTrucialCoast1948]{.selflink}                             94      Trucial Coast 1948
      [csgdVoirol1875EPSG]{.selflink}                               95      Voirol 1875 as defined by EPSG Geodesy Parameters database
      [csgdWGS72TransitBE]{.selflink}                               96      WGS72 Transit Broadcast Ephemeris (WGS 72BE)
      [csgdYoff]{.selflink}                                         97      Yoff
      [csgdAdindan]{.selflink}                                      100     Adindan
      [csgdAinelAbd1970]{.selflink}                                 102     Ain el Abd 1970
      [csgdAmericanSamoaDatum1962]{.selflink}                       103     American Samoa Datum 1962
      [csgdAnna1Astro1965]{.selflink}                               104     Anna 1 Astro 1965 (Cocos Islands 1965)
      [csgdAntiguaIslandAstro1943]{.selflink}                       105     Antigua Island Astro 1943
      [csgdArc1950NGA]{.selflink}                                   106     Arc 1950 as defined by NGA TR8350.2
      [csgdArc1960]{.selflink}                                      107     Arc 1960
      [csgdAscensionIsland1958]{.selflink}                          108     Ascension Island 1958
      [csgdAstroBeaconE1945]{.selflink}                             109     Astro Beacon \"E\" 1945 (Iwo Jima 1945)
      [csgdAstroDOS71s4]{.selflink}                                 110     Astro DOS 71/4 (St. Helena 1971)
      [csgdAstroTernIsland1961]{.selflink}                          111     Astro Tern Island (FRIG) 1961
      [csgdAstronomicalStation1952]{.selflink}                      112     Astronomical Station 1952 (Marcus Island 1952)
      [csgdAyabelleLighthouse]{.selflink}                           115     Ayabelle Lighthouse
      [csgdBellevueIGN]{.selflink}                                  116     Bellevue (IGN)
      [csgdBermuda1957]{.selflink}                                  117     Bermuda 1957
      [csgdBissau]{.selflink}                                       118     Bissau
      [csgdBogotaObservatory]{.selflink}                            119     Bogota Observatory
      [csgdBukitRimpah]{.selflink}                                  120     Bukit Rimpah
      [csgdCampAreaAstro]{.selflink}                                121     Camp Area Astro
      [csgdCampoInchauspe]{.selflink}                               122     Campo Inchauspe
      [csgdCantonAstro1966]{.selflink}                              123     Canton Astro 1966 (Phoenix Islands 1966)
      [csgdCapeNGA]{.selflink}                                      124     Cape as defined by NGA TR8350.2
      [csgdCapeCanaveral]{.selflink}                                125     Cape Canaveral
      [csgdCarthageNGA]{.selflink}                                  126     Carthage as defined by NGA TR8350.2
      [csgdChathamIslandAstro1971]{.selflink}                       127     Chatham Island Astro 1971
      [csgdChuaAstro]{.selflink}                                    128     Chua Astro
      [csgdCorregoAlegre]{.selflink}                                129     Corrego Alegre
      [csgdDabola]{.selflink}                                       130     Dabola
      [csgdDeceptionIslandAntarctica]{.selflink}                    131     Deception Island (Antarctica)
      [csgdDjakartaBatavia]{.selflink}                              132     Djakarta (Batavia)
      [csgdDOS1968]{.selflink}                                      133     DOS 1968
      [csgdEasterIsland1967]{.selflink}                             134     Easter Island 1967
      [csgdFortThomas1955]{.selflink}                               137     Fort Thomas 1955
      [csgdGan1970]{.selflink}                                      138     Gan 1970
      [csgdGraciosaBaseSW1948]{.selflink}                           140     Graciosa Base SW 1948 (Azores Central 1948)
      [csgdGuam1963]{.selflink}                                     141     Guam 1963
      [csgdGunungSegara]{.selflink}                                 142     Gunung Segara
      [csgdGUX1Astro]{.selflink}                                    143     GUX 1 Astro (Solomon 1968)
      [csgdHeratNorth]{.selflink}                                   144     Herat North
      [csgdHjorsey1955]{.selflink}                                  145     Hjorsey 1955
      [csgdHongKong1963]{.selflink}                                 146     Hong Kong 1963
      [csgdHuTzuShan]{.selflink}                                    147     Hu-Tzu-Shan
      [csgdIndian1954]{.selflink}                                   149     Indian 1954
      [csgdIndian1960]{.selflink}                                   150     Indian 1960
      [csgdIndian1975]{.selflink}                                   151     Indian 1975
      [csgdISTS061Astro1968]{.selflink}                             154     ISTS 061 Astro 1968 (South Georgia 1968)
      [csgdISTS073Astro1969]{.selflink}                             155     ISTS 073 Astro 1969 (Diego Garcia)
      [csgdJohnstonIsland1961]{.selflink}                           156     Johnston Island 1961
      [csgdKandawala]{.selflink}                                    157     Kandawala
      [csgdKerguelenIsland1949]{.selflink}                          158     Kerguelen Island 1949
      [csgdKusaieAstro1951]{.selflink}                              160     Kusaie Astro 1951
      [csgdLC5Astro1961]{.selflink}                                 161     L. C. 5 Astro 1961 (Little Cayman 1961)
      [csgdLeigon]{.selflink}                                       162     Leigon
      [csgdLiberia1964]{.selflink}                                  163     Liberia 1964
      [csgdLuzon]{.selflink}                                        164     Luzon 1911
      [csgdMPoralokoNGA]{.selflink}                                 165     M\'Poraloko as defined by NGA TR8350.2
      [csgdMahe1971]{.selflink}                                     166     Mahe 1971
      [csgdMassawa]{.selflink}                                      167     Massawa
      [csgdMerchichNGA]{.selflink}                                  168     Merchich as defined by NGA TR8350.2
      [csgdMidwayAstro1961]{.selflink}                              169     Midway Astro 1961
      [csgdMinna]{.selflink}                                        170     Minna
      [csgdMontserratIslandAstro1958]{.selflink}                    171     Montserrat Island Astro 1958
      [csgdNahrwan]{.selflink}                                      172     Nahrwan 1967
      [csgdNaparimaBWI]{.selflink}                                  173     Naparima, BWI (Naparima 1972)
      [csgdNorthSahara1959NGA]{.selflink}                           176     North Sahara 1959 as defined by NGA TR8350.2
      [csgdObservatorioMeteorologico1939]{.selflink}                177     Observatorio Meteorologico 1939 (Azores Occidental Islands 1939)
      [csgdOldEgyptian1907]{.selflink}                              178     Old Egyptian 1907
      [csgdOldHawaiian]{.selflink}                                  179     Old Hawaiian. This is the datum based on the Clarke 1866 ellipsoid. The Old Hawaiian datum based on the International 1924 ellipsoid is supported through the Named Datum configuration file capability.
      [csgdOman]{.selflink}                                         180     Oman (1954)
      [csgdPicodelasNieves]{.selflink}                              182     Pico de las Nieves
      [csgdPitcairnAstro1967]{.selflink}                            183     Pitcairn Astro 1967
      [csgdPoint58]{.selflink}                                      184     Point 58
      [csgdPointeNoire1948NGA]{.selflink}                           185     Pointe Noire 1948 as defined by NGA TR8350.2
      [csgdPortoSanto1936]{.selflink}                               186     Porto Santo 1936
      [csgdProvisionalSouthChilean1963]{.selflink}                  188     Provisional South Chilean 1963
      [csgdPuertoRico]{.selflink}                                   189     Puerto Rico
      [csgdQatarNational]{.selflink}                                191     Qatar National
      [csgdReunion]{.selflink}                                      193     Reunion
      [csgdRome1940]{.selflink}                                     194     Rome 1940
      [csgdS42Pulkovo1942]{.selflink}                               195     S-42 (Pulkovo 1942)
      [csgdSJTSK]{.selflink}                                        196     S-JTSK (equivalent to MGICS)
      [csgdSantoDOS1965]{.selflink}                                 197     Santo (DOS) 1965
      [csgdSaoBraz]{.selflink}                                      198     Sao Braz (Azores Oriental Islands 1940)
      [csgdSapperHill1943]{.selflink}                               199     Sapper Hill 1943
      [csgdSchwarzeck]{.selflink}                                   200     Schwarzeck
      [csgdSelvagemGrande1938]{.selflink}                           201     Selvagem Grande 1938
      [csgdSouthAsia]{.selflink}                                    203     South Asia
      [csgdTimbalai1948]{.selflink}                                 205     Timbalai 1948
      [csgdTristanAstro1968]{.selflink}                             207     Tristan Astro 1968
      [csgdVitiLevu1916]{.selflink}                                 208     Viti Levu 1916
      [csgdVoirol1960NGA]{.selflink}                                209     Voirol 1960 (Voirol Unifie) as defined by NGA TR8350.2
      [csgdWakeIslandAstro1952]{.selflink}                          210     Wake Island Astro 1952
      [csgdWakeEniwetok1960]{.selflink}                             211     Wake-Eniwetok 1960 (Marshall Islands 1960)
      [csgdYacare]{.selflink}                                       214     Yacare
      [csgdZanderij]{.selflink}                                     215     Zanderij
      [csgdIndianIndiaAndNepal]{.selflink}                          301     Indian (India and Nepal)
      [csgdIndianPakistan]{.selflink}                               302     Indian (Pakistan)
      [csgdCoordSys1937Estonia]{.selflink}                          303     Co-Ordinate System 1937 of Estonia
      [csgdSierraLeone1960]{.selflink}                              304     Sierra Leone 1960
      [csgdHermannskogel]{.selflink}                                305     Hermannskogel
      [csgdSwedishRT90]{.selflink}                                  306     Rikets koordinatsystem 1990 (RT90)
      [csgdSamboja]{.selflink}                                      307     Samboja
      [csgdLithuania1994ETRS89]{.selflink}                          308     Lithuania 1994 (LKS94), a densification from ETRS89
      [csgdNAD83HARN]{.selflink}                                    309     North American 1983 - HARN Upgrade
      [csgdArc1950EPSG]{.selflink}                                  310     Arc 1950 as defined by EPSG Geodesy Parameters database
      [csgdCapeEPSG]{.selflink}                                     311     Cape as defined by EPSG Geodesy Parameters database
      [csgdCarthageEPSG]{.selflink}                                 312     Carthage as defined by EPSG Geodesy Parameters database
      [csgdMPoralokoEPSG]{.selflink}                                313     M'Poraloko as defined by EPSG Geodesy Parameters database
      [csgdMerchichEPSG]{.selflink}                                 314     Merchich as defined by EPSG Geodesy Parameters database
      [csgdNorthSahara1959EPSG]{.selflink}                          315     North Sahara 1959 as defined by EPSG Geodesy Parameters database. In version 5.0 of this database EPSG redefined this datum to be identical to the NGA definition ([csgdNorthSahara1959NGA]{.code}). In earlier versions EPSG used a slightly different ellipsoid.
      [csgdPointeNoire1948EPSG]{.selflink}                          316     Pointe Noire 1948 as defined by EPSG Geodesy Parameters database
      [csgdVoirol1874NGA]{.selflink}                                318     Voirol 1874 as defined by NGA TR8350.2
      [csgdReseauGeodFrancais1993]{.selflink}                       319     Reseau Geodesique Francais 1993 (RGF93)
      [csgdHartebeesthoek94]{.selflink}                             320     Hartebeesthoek 94
      [csgdCH1903]{.selflink}                                       321     CH1903
      [csgdCH1903Plus]{.selflink}                                   322     CH1903+
      [csgdCHTRF95]{.selflink}                                      323     CHTRF95
      [csgdJapanGeodDatum2000]{.selflink}                           324     Japan Geodetic Datum 2000
      [csgdNZGeodDatum2000]{.selflink}                              325     New Zealand Geodetic Datum 2000
      [csgdKoreanDatum1995]{.selflink}                              326     Korean Datum 1995
      [csgdHongKong1980]{.selflink}                                 327     Hong Kong 1980
      [csgdTWD67]{.selflink}                                        328     Taiwan Datum using GRS 1967
      [csgdTWD97]{.selflink}                                        329     Taiwan Datum 1997
      [csgdKalianpur1937]{.selflink}                                330     Kalianpur 1937
      [csgdKalianpur1962]{.selflink}                                331     Kalianpur 1962
      [csgdKalianpur1975]{.selflink}                                332     Kalianpur 1975
      [csgdHungarianStereo1863]{.selflink}                          333     Hungarian Stereo Datum 1863
      [csgdHungarianFasching1909]{.selflink}                        334     Hungarian Fasching 1909 (HD1909)
      [csgdIRENET95]{.selflink}                                     335     IRENET95, derived from ETRS89
      [csgdEUREFFIN]{.selflink}                                     336     EUREF-FIN, derived from ETRS89
      [csgdITRF2000]{.selflink}                                     337     IERS International Terrestrial Reference Frame 2000
      [csgdTimbalaiSabah]{.selflink}                                338     Timbalai (Sabah)
      [csgdTimbalaiSarawak]{.selflink}                              339     Timbalai (Sarawak)
      [csgdDatumBaseSE]{.selflink}                                  340     Datum Base SE (Porto Santo 1995)
      [csgdGeocDatumMalaysia2000]{.selflink}                        341     Geocentric Datum of Malaysia (GDM2000)
      [csgdMAGNASIRGAS]{.selflink}                                  342     MAGNA-SIRGAS
      [csgdSIRGAS2000]{.selflink}                                   343     SIRGAS 2000
      [csgdHDKS]{.selflink}                                         344     HDKS (HR1901)
      [csgdD48]{.selflink}                                          345     D48 (Slovenija)
      [csgdMK]{.selflink}                                           346     MK (Macedonia)
      [csgdSWEREF99]{.selflink}                                     347     SWEREF 99
      [csgdPulkovo1942adj83]{.selflink}                             348     Pulkovo 1942(83)
      [csgdPulkovo1942adj58]{.selflink}                             349     Pulkovo 1942(58)
      [csgdNAD83CSRS]{.selflink}                                    350     NAD83(CSRS)
      [csgdNAD83NSRS2007]{.selflink}                                351     NAD83(NSRS 2007)
      [csgdUnknowncseAiry1830]{.selflink}                           352     Unknown datum on Airy 1830
      [csgdUnknowncseModAiry]{.selflink}                            353     Unknown datum on Airy Modified 1849
      [csgdUnknowncseAustralianNational]{.selflink}                 354     Unknown datum on Australian National
      [csgdUnknowncseBessel1841]{.selflink}                         355     Unknown datum on Bessel 1841
      [csgdUnknowncseModifiedBessel]{.selflink}                     356     Unknown datum on Bessel Modified
      [csgdUnknowncseBessel1841Namibia]{.selflink}                  357     Unknown datum on Bessel Namibia
      [csgdUnknowncseClarke1858EPSG]{.selflink}                     358     Unknown datum on Clarke 1858
      [csgdUnknowncseClarke1866]{.selflink}                         359     Unknown datum on Clarke 1866
      [csgdUnknowncseClarke1880Benoit]{.selflink}                   360     Unknown datum on Clarke 1880 (Benoit)
      [csgdUnknowncseClarke1880IGN]{.selflink}                      361     Unknown datum on Clarke 1880 (IGN)
      [csgdUnknowncseClarke1880NGA]{.selflink}                      362     Unknown datum on Clarke 1880 (RGS)
      [csgdUnknowncseClarke1880Arc]{.selflink}                      363     Unknown datum on Clarke 1880 (Arc)
      [csgdUnknowncseClarke1880SGA1922]{.selflink}                  364     Unknown datum on Clarke 1880 (SGA 1922)
      [csgdUnknowncseEverest1830Adj1937]{.selflink}                 365     Unknown datum on Everest 1830 (1937)
      [csgdUnknowncseEverestBruneiAndEMalaysia1967]{.selflink}      366     Unknown datum on Everest 1830 (1967)
      [csgdUnknowncseEverestSingaporeAndWMalaysia1948]{.selflink}   367     Unknown datum on Everest 1830 Modified
      [csgdUnknowncseGRS80]{.selflink}                              368     Unknown datum on GRS 1980
      [csgdUnknowncseHelmert1906]{.selflink}                        369     Unknown datum on Helmert 1906
      [csgdUnknowncseIndoNational1974]{.selflink}                   370     Unknown datum on Indonesian National
      [csgdUnknowncseInternational]{.selflink}                      371     Unknown datum on International 1924
      [csgdUnknowncseKrassovsky]{.selflink}                         372     Unknown datum on Krassowsky 1940
      [csgdUnknowncseNWL9D]{.selflink}                              373     Unknown datum on NWL 9D
      [csgdUnknowncsePlessis1817]{.selflink}                        374     Unknown datum on Plessis 1817
      [csgdUnknowncseStruve]{.selflink}                             375     Unknown datum on Struve 1860
      [csgdUnknowncseWarOffice]{.selflink}                          376     Unknown datum on War Office
      [csgdUnknowncseWGS84]{.selflink}                              377     Unknown datum on WGS 84
      [csgdUnknowncseGEM10C]{.selflink}                             378     Unknown datum on GEM 10C
      [csgdUnknowncseOSU86F]{.selflink}                             379     Unknown datum on OSU86F
      [csgdUnknowncseOSU91A]{.selflink}                             380     Unknown datum on OSU91A
      [csgdUnknowncseClarke1880EPSG]{.selflink}                     381     Unknown datum on Clarke 1880
      [csgdUnknowncseGRS1967]{.selflink}                            382     Unknown datum on GRS 1967
      [csgdUnknowncseAvgTerrestrialSystem1977]{.selflink}           383     Unknown datum on ATS 1977
      [csgdUnknowncseEverest1830IndianFeet1865]{.selflink}          384     Unknown datum on Everest 1830
      [csgdUnknowncseWGS72]{.selflink}                              385     Unknown datum on WGS 72
      [csgdUnknowncseEverest1830Def1962]{.selflink}                 386     Unknown datum on Everest 1830 (1962)
      [csgdUnknowncseEverest1830Def1975]{.selflink}                 387     Unknown datum on Everest 1830 (1975)
      [csgdONGD14]{.selflink}                                       388     Oman National Geodetic Datum 2014 (ONGD14)
      [csgdRD83]{.selflink}                                         389     Rauenberg Datum/83 (RD/83)
      [csgdPD83]{.selflink}                                         390     Potsdam Datum/83 (PD/83)
      [csgdGDA2020]{.selflink}                                      391     Geocentric Datum of Australia 2020
      [csgdRSRGD2000]{.selflink}                                    392     Ross Sea Region Geodetic Datum 2000
      [csgdNAD83NSRS2011]{.selflink}                                393     NAD83(NSRS 2011)
      [csgdNAD83NSRSPA11]{.selflink}                                394     NAD83(NSRS PA11)
      [csgdNAD83NSRSMA11]{.selflink}                                395     NAD83(NSRS MA11)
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
The definitions of these datums come primarily from two sources:
National Geospatial-Intelligence Agency (NGA) Standardization Document
STND.0036_1.0.0_WGS84 (July 2014) and the EPSG Geodetic Parameter
Dataset, version 10.081 (January 2023), published by the Geodesy
Subcommittee of the Geomatics Committee of the International Association
of Oil and Gas Producers (OGP). Where conflicts between these two
sources exist, both definitions are provided and the names indicate the
source.

Each constant having a positive value corresponds to a single standard
(predefined) geodetic datum. The two constants having negative values
have special meaning:

- [csgdNamed]{.code} indicates that the geodetic datum is defined by one
  of the entries in the *NamedHDatum.ini* configuration file. This value
  cannot be used to set the **GeogSpace** and **DatumTransformation**
  properties referenced above, but may be reported as the value when the
  properties are retrieved.
- [csgdUndefined]{.code} indicates the undefined condition and hence
  does not correspond to any standard (predefined) or named
  (configurable) datum. This value cannot be used with the
  **GeogSpace.GeodeticDatumVal** property but can be used with the two
  **DatumTransformation** properties.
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
