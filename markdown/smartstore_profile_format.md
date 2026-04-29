### SmartStore Profile Format {#t121744 .heading3}

The GMSS Profile is output as a simple text file. Because this file may
contain a database password, you are encouraged to use security
precautions. The file consists of a key word and equal sign followed by
a data item. The following file is an example of a profile:

`DATABASETYPE=Access.GDatabase`{.monospace}\
`DATABASENAME=C:\Warehouses\USSampleData.mdb`{.monospace}\
`CONNECTSTRING=`{.monospace}\
`CONNECTNAME=USSampleData`{.monospace}\
`ALIASTABLE=GAliasTable`{.monospace}\
`COORDSYSTABLE=GCoordSystem`{.monospace}\
`MAPFILENAME=C:\Warehouses\SmartStoreDemo.ddc`{.monospace}\
`COORDSYSFILENAME=C:\Warehouses\SmartStoreDemo.csf`{.monospace}

`PUBLISHTO3D=True`{.monospace}\
`"LAYER=Cities,ID,CITY_NAME,POP,WHPOP,BLKPOP,HISPPOP,ASIANPOP,MEDAGEMAL,MEDAGEFEM,POP_EDU,ED_LT_HS,EDHS,EDSOMCOL,EDCOL,EDGRAD,SQMILES,TOTCRIME,AVETEMP,ANNULRAIN,ANNULSNOW,STATE_NAME,Geometry,Geometry_sk"`{.monospace}\
`"LAYER=Counties,ID,FIPS,COUNTY_NAME,STATE_FIPS,STATE_NAME,POP,WHPOP,BLKPOP,HISPPOP,ASIANPOP,MEDAGEMAL,MEDAGEFEM,POP_EDU,ED_LT_HS,EDHS,EDSOMCOL,EDCOL,EDGRAD,SQMILES,TOTCRIME,AVETEMP,ANNULRAIN,ANNULSNOW,Geometry,Geometry_sk"`{.monospace}\
`"LAYER=HighwayInterchange,ID,Geometry,Geometry_sk"`{.monospace}\
`"LAYER=Interstates,ID,ROUTE_NUMBER,Geometry,Geometry_sk"`{.monospace}\
`"LAYER=States,ID,FIPS,STATE_NAME,STAABBRV,ST_PLACE,ST_COUNTY,POP,WHPOP,BLKPOP,HISPPOP,ASIANPOP,MEDAGEMAL,MEDAGEFEM,POP_EDU,ED_LT_HS,EDHS,EDSOMCOL,EDCOL,EDGRAD,SQMILES,TOTCRIME,AVETEMP,ANNULRAIN,ANNULSNOW,Geometry,Geometry_sk"`{.monospace}

+---------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                  |
|                                                                           |
| [Overview of the Publish to GeoMedia SmartStore Warehouse                 |
| Utility](121739.htm){target="_self"}                                      |
|                                                                           |
| [Publishing the SmartStore                                                |
| Warehouse](smartprofpublishing_the_smartstore_wareho.htm){target="_self"} |
|                                                                           |
| [Publish to GeoMedia SmartStore Warehouse Dialog                          |
| Box](smartprofpublish_to_geomedia_smartstore_w.htm){target="_self"}       |
|                                                                           |
| [Publish to GeoMedia SmartStore                                           |
| Warehouse](publish_to_geomedia_smartstore_warehouse.htm){target="_self"}  |
|                                                                           |
| [Log File Format](log_file_format.htm){target="_self"}                    |
|                                                                           |
| [About Hexagon](573725_12.htm){target="_self"}                            |
|                                                                           |
| [Product Documentation Copyright and Terms of                             |
| Use](759985_11.htm){target="_self"}                                       |
+---------------------------------------------------------------------------+
