# CSGeodeticDatum Constants

### Description

The **CSGeodeticDatumConstants** enumeration is used with the
**GeogSpace.GeodeticDatumVal**,
**DatumTransformation.ForwardInputSpaceGeodeticDatumVal**, and
**DatumTransformation.ForwardOutputSpaceGeodeticDatumVal** properties as
the list of available horizontal geodetic datums. The definitions of
these datums come primarily from two sources: National
Geospatial-Intelligence Agency (NGA) Technical Report 8350.2, Third
Edition Amendment 2 (June 2004) and the European Petroleum Survey Group
(EPSG) Geodesy Parameters database, version 6.5.3 (June 2004). Where
conflicts between these two sources exist, both definitions are provided
and the names indicate the source.

Each of the constants having a positive value corresponds to a single
standard (predefined) geodetic datum. The two constants having negative
values have special meaning. ***csgdNamed*** indicates that the geodetic
datum is defined by one of the entries in the *NamedHDatum.ini*
configuration file. This value cannot be used to set the GeogSpace and
DatumTransformation properties referenced above, but may be reported as
the value when the properties are retrieved. ***csgdUndefined***
indicates the undefined condition and hence does not correspond to any
standard (predefined) or named (configurable) datum. This value cannot
be used with the **GeogSpace.GeodeticDatumVal** property but may be used
with the two DatumTransformation properties.

  ----------------------------------------- ----------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Constant**                              **Value**   **Meaning**
  ***csgdNamed***                           -2          Named
  ***csgdUndefined***                       -1          Undefined
  ***csgdUserDefined***                     0           User-defined
  ***csgdAFG***                             1           AFG (Afgooye)
  ***csgdAustralian1966***                  2           Australian Geodetic 1966
  ***csgdAustralian1984***                  3           Australian Geodetic 1984
  ***csgdEuropean1950***                    4           European 1950
  ***csgdEuropean1979***                    5           European 1979
  ***csgdGeodDatum1949***                   6           Geodetic Datum 1949
  ***csgdIndian***                          7           Indian
  ***csgdIreland1965***                     8           Ireland 1965
  ***csgdNAD27***                           9           North American 1927
  ***csgdNAD83***                           10          North American 1983
  ***csgdOrdnanceSurveyGreatBritain***      11          Ordnance Survey of Great Britain 1936
  ***csgdPulkovo1942***                     12          Pulkovo 1942
  ***csgdQornoq***                          13          Qornoq
  ***csgdTokyo***                           14          Tokyo
  ***csgdWGS66***                           15          WGS 66
  ***csgdWGS72***                           16          WGS 72
  ***csgdWGS84***                           17          WGS 84
  ***csgdSAD1956***                         18          South American 1956
  ***csgdSAD1969***                         19          South American 1969
  ***csgdIndonesian1974***                  20          Indonesian 1974
  ***csgdWGS60***                           21          WGS 60
  ***csgdTananObservatory1925***            22          Tananarive Observatory 1925
  ***csgdKertau1948***                      23          Kertau 1948
  ***csgdPotsdam***                         24          Potsdam
  ***csgdUSStandard***                      25          United States Standard
  ***csgdMGICS***                           26          MGICS (equivalent to S-JTSK)
  ***csgdGeocDatumOfAustralia94***          27          Geocentric Datum of Australia (GDA94)
  ***csgdAgadez***                          28          Agadez
  ***csgdAmersfoort***                      29          Amersfoort
  ***csgdAncienneTriangFrancaise***         30          Ancienne Triangulation Francaise (ATF)
  ***csgdAratu***                           31          Aratu
  ***csgdAvgTerrestrialSystem1977***        32          Average Terrestrial System 1977 (ATS77)
  ***csgdBarbados***                        33          Barbados
  ***csgdBatavia***                         34          Batavia
  ***csgdBeduaram***                        35          Beduaram
  ***csgdBeijing1954***                     36          Beijing 1954
  ***csgdBern1898***                        37          Bern 1898
  ***csgdBern1938***                        38          Bern 1938
  ***csgdCamacupa***                        39          Camacupa
  ***csgdConakry1905***                     40          Conakry 1905
  ***csgdCotedIvoire***                     41          Cote d'Ivoire
  ***csgdDatum73***                         42          Datum 73
  ***csgdDealulPiscului1933***              43          Dealul Piscului 1933
  ***csgdDealulPiscului1970***              44          Dealul Piscului 1970
  ***csgdDeirezZor***                       45          Deir ez Zor
  ***csgdDeutscheHauptdreiecksnetz***       46          Deutsche Hauptdreiecksnetz (DHDN)
  ***csgdDouala***                          47          Douala
  ***csgdEuropean1987***                    48          European 1987
  ***csgdETRS89***                          49          European Terrestrial Reference System 1989
  ***csgdFahud***                           50          Fahud
  ***csgdGaroua***                          51          Garoua
  ***csgdGreek***                           52          Greek
  ***csgdGreekGRS1987***                    53          Greek Geodetic Reference System 1987
  ***csgdGuyaneFrancaise***                 54          Guyane Francaise
  ***csgdHitoXVIII1963***                   55          Hito XVIII 1963
  ***csgdHungarianDatum1972***              56          Hungarian Datum 1972 (HD72)
  ***csgdJamaica1875***                     57          Jamaica 1875
  ***csgdJamaica1969***                     58          Jamaica 1969
  ***csgdKalianpur1880***                   59          Kalianpur 1880
  ***csgdKKJ***                             60          Kartastokoordinaattijarjestelma
  ***csgdKuwaitOilCompany***                61          Kuwait Oil Company (KOC)
  ***csgdKuwaitUtility***                   62          Kuwait Utility (KUDAMS)
  ***csgdLaCanoa***                         63          La Canoa
  ***csgdLake***                            64          Lake
  ***csgdLisbon***                          65          Lisbon
  ***csgdLomaQuintana***                    66          Loma Quintana
  ***csgdLome***                            67          Lome
  ***csgdMakassar***                        68          Makassar
  ***csgdMalongo1987***                     69          Malongo 1987
  ***csgdManoca***                          70          Manoca
  ***csgdMhast***                           71          Mhast
  ***csgdMilitarGeogInstitut***             72          Militar-Geographische Institut (MGI)
  ***csgdMonteMario***                      73          Monte Mario
  ***csgdNationalGeodeticNetwork***         74          National Geodetic Network (NGN)
  ***csgdNGO1948***                         75          NGO 1948
  ***csgdNorddeGuerre***                    76          Nord de Guerre
  ***csgdNouvelleTriangFrancaise***         77          Nouvelle Triangulation Francaise (NTF)
  ***csgdNSWC9Z2***                         78          NSWC 9Z-2
  ***csgdOSSN1980***                        79          OS (SN) 1980
  ***csgdOSGB1970SN***                      80          OSGB 1970 (SN)
  ***csgdPadang1884***                      81          Padang 1884
  ***csgdPalestine1923***                   82          Palestine 1923
  ***csgdPulkovo1995***                     83          Pulkovo 1995
  ***csgdQatar1948***                       84          Qatar 1948
  ***csgdReseauNationalBelge1950***         85          Reseau National Belge 1950 (Belge 1950)
  ***csgdReseauNationalBelge1972***         86          Reseau National Belge 1972 (Belge 1972)
  ***csgdSegora***                          87          Segora
  ***csgdSerindung***                       88          Serindung
  ***csgdSwedishRT38***                     89          Stockholm 1938 (RT38)
  ***csgdSudan***                           90          Sudan
  ***csgdTM65***                            91          TM65
  ***csgdTM75***                            92          TM75
  ***csgdTrinidad1903***                    93          Trinidad 1903
  ***csgdTrucialCoast1948***                94          Trucial Coast 1948
  ***csgdVoirol1875EPSG***                  95          Voirol 1875 as defined by EPSG Geodesy Parameters database
  ***csgdWGS72TransitBE***                  96          WGS72 Transit Broadcast Ephemeris (WGS 72BE)
  ***csgdYoff***                            97          Yoff
  ***csgdAdindan***                         100         Adindan
  ***csgdAinelAbd1970***                    102         Ain el Abd 1970
  ***csgdAmericanSamoaDatum1962***          103         American Samoa Datum 1962
  ***csgdAnna1Astro1965***                  104         Anna 1 Astro 1965
  ***csgdAntiguaIslandAstro1943***          105         Antigua Island Astro 1943
  ***csgdArc1950NGA***                      106         Arc 1950 as defined by NGA TR8350.2
  ***csgdArc1960***                         107         Arc 1960
  ***csgdAscensionIsland1958***             108         Ascension Island 1958
  ***csgdAstroBeaconE1945***                109         Astro Beacon \"E\" 1945
  ***csgdAstroDOS71s4***                    110         Astro DOS 71/4
  ***csgdAstroTernIsland1961***             111         Astro Tern Island (FRIG) 1961
  ***csgdAstronomicalStation1952***         112         Astronomical Station 1952
  ***csgdAyabelleLighthouse***              115         Ayabelle Lighthouse
  ***csgdBellevueIGN***                     116         Bellevue (IGN)
  ***csgdBermuda1957***                     117         Bermuda 1957
  ***csgdBissau***                          118         Bissau
  ***csgdBogotaObservatory***               119         Bogota Observatory
  ***csgdBukitRimpah***                     120         Bukit Rimpah
  ***csgdCampAreaAstro***                   121         Camp Area Astro
  ***csgdCampoInchauspe***                  122         Campo Inchauspe
  ***csgdCantonAstro1966***                 123         Canton Astro 1966
  ***csgdCapeNGA***                         124         Cape as defined by NGA TR8350.2
  ***csgdCapeCanaveral***                   125         Cape Canaveral
  ***csgdCarthageNGA***                     126         Carthage as defined by NGA TR8350.2
  ***csgdChathamIslandAstro1971***          127         Chatham Island Astro 1971
  ***csgdChuaAstro***                       128         Chua Astro
  ***csgdCorregoAlegre***                   129         Corrego Alegre
  ***csgdDabola***                          130         Dabola
  ***csgdDeceptionIslandAntarctica***       131         Deception Island (Antarctica)
  ***csgdDjakartaBatavia***                 132         Djakarta (Batavia)
  ***csgdDOS1968***                         133         DOS 1968
  ***csgdEasterIsland1967***                134         Easter Island 1967
  ***csgdFortThomas1955***                  137         Fort Thomas 1955
  ***csgdGan1970***                         138         Gan 1970
  ***csgdGraciosaBaseSW1948***              140         Graciosa Base SW 1948
  ***csgdGuam1963***                        141         Guam 1963
  ***csgdGunungSegara***                    142         Gunung Segara
  ***csgdGUX1Astro***                       143         GUX 1 Astro
  ***csgdHeratNorth***                      144         Herat North
  ***csgdHjorsey1955***                     145         Hjorsey 1955
  ***csgdHongKong1963***                    146         Hong Kong 1963
  ***csgdHuTzuShan***                       147         Hu-Tzu-Shan
  ***csgdIndian1954***                      149         Indian 1954
  ***csgdIndian1960***                      150         Indian 1960
  ***csgdIndian1975***                      151         Indian 1975
  ***csgdISTS061Astro1968***                154         ISTS 061 Astro 1968
  ***csgdISTS073Astro1969***                155         ISTS 073 Astro 1969
  ***csgdJohnstonIsland1961***              156         Johnston Island 1961
  ***csgdKandawala***                       157         Kandawala
  ***csgdKerguelenIsland1949***             158         Kerguelen Island 1949
  ***csgdKusaieAstro1951***                 160         Kusaie Astro 1951
  ***csgdLC5Astro1961***                    161         L. C. 5 Astro 1961
  ***csgdLeigon***                          162         Leigon
  ***csgdLiberia1964***                     163         Liberia 1964
  ***csgdLuzon***                           164         Luzon 1911
  ***csgdMPoralokoNGA***                    165         M\'Poraloko as defined by NGA TR8350.2
  ***csgdMahe1971***                        166         Mahe 1971
  ***csgdMassawa***                         167         Massawa
  ***csgdMerchichNGA***                     168         Merchich as defined by NGA TR8350.2
  ***csgdMidwayAstro1961***                 169         Midway Astro 1961
  ***csgdMinna***                           170         Minna
  ***csgdMontserratIslandAstro1958***       171         Montserrat Island Astro 1958
  ***csgdNahrwan***                         172         Nahrwan 1967
  ***csgdNaparimaBWI***                     173         Naparima, BWI (Naparima 1972)
  ***csgdNorthSahara1959NGA***              176         North Sahara 1959 as defined by NGA TR8350.2
  ***csgdObservatorioMeteorologico1939***   177         Observatorio Meteorologico 1939
  ***csgdOldEgyptian1907***                 178         Old Egyptian 1907
  ***csgdOldHawaiian***                     179         Old Hawaiian (This is the datum based on the Clarke 1866 ellipsoid. Note that there exists a datum with the same name that is based upon the International 1924 ellipsoid -- we do not support that datum directly in this enumeration. The Old Hawaiian datum based on the International 1924 ellipsoid is supported through the Named Datum configuration file capability.)
  ***csgdOman***                            180         Oman
  ***csgdPicodelasNieves***                 182         Pico de las Nieves
  ***csgdPitcairnAstro1967***               183         Pitcairn Astro 1967
  ***csgdPoint58***                         184         Point 58
  ***csgdPointeNoire1948NGA***              185         Pointe Noire 1948 as defined by NGA TR8350.2
  ***csgdPortoSanto1936***                  186         Porto Santo 1936
  ***csgdProvisionalSouthChilean1963***     188         Provisional South Chilean 1963
  ***csgdPuertoRico***                      189         Puerto Rico
  ***csgdQatarNational***                   191         Qatar National
  ***csgdReunion***                         193         Reunion
  ***csgdRome1940***                        194         Rome 1940
  ***csgdS42Pulkovo1942***                  195         S-42 (Pulkovo 1942)
  ***csgdSJTSK***                           196         S-JTSK (equivalent to MGICS)
  ***csgdSantoDOS1965***                    197         Santo (DOS) 1965
  ***csgdSaoBraz***                         198         Sao Braz
  ***csgdSapperHill1943***                  199         Sapper Hill 1943
  ***csgdSchwarzeck***                      200         Schwarzeck
  ***csgdSelvagemGrande1938***              201         Selvagem Grande 1938
  ***csgdSouthAsia***                       203         South Asia
  ***csgdTimbalai1948***                    205         Timbalai 1948
  ***csgdTristanAstro1968***                207         Tristan Astro 1968
  ***csgdVitiLevu1916***                    208         Viti Levu 1916
  ***csgdVoirol1960NGA***                   209         Voirol 1960 (Voirol Unifie) as defined by NGA TR8350.2
  ***csgdWakeIslandAstro1952***             210         Wake Island Astro 1952
  ***csgdWakeEniwetok1960***                211         Wake-Eniwetok 1960
  ***csgdYacare***                          214         Yacare
  ***csgdZanderij***                        215         Zanderij
  ***csgdIndianIndiaAndNepal***             301         Indian (India and Nepal)
  ***csgdIndianPakistan***                  302         Indian (Pakistan)
  ***csgdCoordSys1937Estonia***             303         Co-Ordinate System 1937 of Estonia
  ***csgdSierraLeone1960***                 304         Sierra Leone 1960
  ***csgdHermannskogel***                   305         Hermannskogel
  ***csgdSwedishRT90***                     306         Rikets koordinatsystem 1990 (RT90)
  ***csgdSamboja***                         307         Samboja
  ***csgdLithuania1994ETRS89***             308         Lithuania 1994 (LKS94), a densification from ETRS89
  ***csgdNAD83HARN***                       309         North American 1983 - HARN Upgrade
  ***csgdArc1950EPSG***                     310         Arc 1950 as defined by EPSG Geodesy Parameters database
  ***csgdCapeEPSG***                        311         Cape as defined by EPSG Geodesy Parameters database
  ***csgdCarthageEPSG***                    312         Carthage as defined by EPSG Geodesy Parameters database
  ***csgdMPoralokoEPSG***                   313         M'Poraloko as defined by EPSG Geodesy Parameters database
  ***csgdMerchichEPSG***                    314         Merchich as defined by EPSG Geodesy Parameters database
  ***csgdNorthSahara1959EPSG***             315         North Sahara 1959 as defined by EPSG Geodesy Parameters database. In version 5.0 of this database EPSG redefined this datum to be identical to the NGA definition (***csgdNorthSahara1959NGA***). In earlier versions EPSG used a slightly different ellipsoid.
  ***csgdPointeNoire1948EPSG***             316         Pointe Noire 1948 as defined by EPSG Geodesy Parameters database
  ***csgdVoirol1874NGA***                   318         Voirol 1874 as defined by NGA TR8350.2
  ***csgdReseauGeodFrancais1993***          319         Reseau Geodesique Francais 1993 (RGF93)
  ***csgdHartebeesthoek94***                320         Hartebeesthoek 94
  ***csgdCH1903***                          321         CH1903
  ***csgdCH1903Plus***                      322         CH1903+
  ***csgdCHTRF95***                         323         CHTRF95
  ***csgdJapanGeodDatum2000***              324         Japan Geodetic Datum 2000
  ***csgdNZGeodDatum2000***                 325         New Zealand Geodetic Datum 2000
  ***csgdKoreanDatum1995***                 326         Korean Datum 1995
  ***csgdHongKong1980***                    327         Hong Kong 1980
  ***csgdTWD67***                           328         Taiwan Datum using GRS 1967
  ***csgdTWD97***                           329         Taiwan Datum 1997
  ***csgdKalianpur1937***                   330         Kalianpur 1937
  ***csgdKalianpur1962***                   331         Kalianpur 1962
  ***csgdKalianpur1975***                   332         Kalianpur 1975
  ***csgdHungarianStereo1863***             333         Hungarian Stereo Datum 1863
  ***csgdHungarianFasching1909***           334         Hungarian Fasching 1909
  ***csgdIRENET95***                        335         IRENET95, derived from ETRS89
  ***csgdEUREFFIN***                        336         EUREF-FIN, derived from ETRS89
  ***csgdITRF2000***                        337         International Terrestrial Reference Frame 2000
  ***csgdTimbalaiSabah***                   338         Timbalai (Sabah)
  ***csgdTimbalaiSarawak***                 339         Timbalai (Sarawak)
  ***csgdDatumBaseSE***                     340         Datum Base SE (Porto Santo 1995)
  ***csgdGeocDatumMalaysia2000***           341         Geocentric Datum of Malaysia (GDM2000)
  ***csgdMAGNASIRGAS***                     342         MAGNA-SIRGAS
  ***csgdSIRGAS2000***                      343         SIRGAS 2000
  ***csgdHDKS***                            344         HDKS (HR1901)
  ***csgdD48***                             345         D48
  ***csgdMK***                              346         MK
  ***csgdSWEREF99***                        347         SWEREF 99
  ----------------------------------------- ----------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
