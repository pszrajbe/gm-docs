# DatumTransformation Object

### Description

The **DatumTransformation** object defines a datum transformation model
and defines its parameters for the transformation of coordinates between
different datums. A **DatumTransformation** object may be configured to
transform between either two horizontal geodetic datums or two vertical
datums.

Properties for the **DatumTransformation** object provide the definition
or retrieval of the following information:

- Datum transformation model (**ModelTypeVal** and **ModelTypeStr**).
  Example models include: Bursa-Wolf, NADCON NAD27 to NAD83 (NGS Version
  2.10), NGA Earth Gravity Model (EGM96).
- Collection of all available datum transformation model names
  (**DatumTransModelTypeStrings**).
- Model specific parameters (**BursaWolf**, **ComplexPolynomial**,
  **MultipleRegression**, **SecondDegreePolynomial**,
  **StandardMolodensky**, and **User-Supplied**).
- Horizontal geodetic datums between which this transformation
  transforms (**ForwardInputSpaceGeodeticDatumVal**,
  **ForwardInputSpaceGeodeticDatumStr**,
  **ForwardOutputSpaceGeodeticDatumVal** and
  **ForwardOutputSpaceGeodeticDatumStr**).
- Collection of all available geodetic datum names
  (**GeodeticDatumStrings**).
- Vertical datums between which this transformation transforms
  (**ForwardInputSpaceVerticalDatumVal**,
  **ForwardInputSpaceVerticalDatumStr**,
  **ForwardOutputSpaceVerticalDatumVal** and
  **ForwardOutputSpaceVerticalDatumStr**).
- Collection of all available vertical datum names
  (**VerticalDatumStrings**).
- Direction of transformation (**Direction**).
- Informational name and description (**Name** and **Description**).

Methods perform the following actions on the **DatumTransformation**
object:

- Copy the **DatumTransformation** object's definition into another
  existing **DatumTransformation** object.
- Transform a single point or an array points between the two datums.
- Check for a valid transformation.

### Remarks

**Model specific notes for Canadian National Transformation (2.0):**

The Canadian National Transformation is a datum transformation model for
the conversion of geographic points from the NAD27 horizontal datum to
the NAD83 horizontal datum, or vice versa, to match points obtained from
the Canadian National Transformation PC program \"INTGRID\", version
2.0.

This model was obtained from the Geodetic Survey Division, Geomatics
Canada and has been implemented within GeoMedia.

This model performs a lookup of grid points within a binary grid file
containing regularly spaced longitude and latitude shifts. This model
then interpolates, using a bilinear interpolation algorithm, within the
appropriate quad to produce the shifts at a point. These shifts are then
applied to the original coordinate to produce the transformed
coordinate.

Please note that users of the Canadian National Transformation must
obtain the required grid file, Ntv2_0.gsb, and place it in the
\"cssruntm\\cfg\\canada\" folder found under the folder where their
GeoMedia-based application\'s executable files were delivered. This grid
file may be obtained from:

Geodetic Survey Division, Geomatics Canada\
Natural Resources Canada\
615 Booth Street\
Ottawa, Ontario K1A0E9 CANADA\

The Canadian National Transformation (version 2.0) has been adopted by
the Australian Intergovernmental Committee on Surveying and Mapping
(ICSM) as the official high-accuracy transformation between the old
Australian horizontal datums (AGD66 or AGD84, depending upon location)
and the new official horizontal datum (GDA94). Grid files are published
on the World Wide Web. The use of the Canadian National Transformation
model for Australia has been included in the default entries in the
autodt.ini configuration file. However, users will need to obtain the
desired grid file from the Australian authorities, place it in the
\"cssruntm\\cfg\\canada\" folder, and edit the
\"\\cssruntm\\cfg\\canada\\area.ini\" file to reference the grid file by
name.

The Canadian National Transformation (version 2.0) has also been adopted
by Land Information New Zealand (LINZ) as the official high-accuracy
transformation between the old New Zealand Geodetic Datum 1949 and the
new official horizontal datum (New Zealand Geodetic Datum 2000). A grid
file is available from LINZ on the World Wide Web. The use of the
Canadian National Transformation model for New Zealand has been included
in the default entries in the autodt.ini configuration file. However,
users will need to obtain the desired grid file from LINZ, place it in
the \"cssruntm\\cfg\\canada\" folder, and edit the
\"\\cssruntm\\cfg\\canada\\area.ini\" file to reference the grid file by
name.

When the Canadian National Transformation model interpolates a given
point, it checks a configurable text file,
\"cssruntm\\cfg\\canada\\area.ini\", for the name of the gridded data
file to use. Only the first valid grid file found will be used during
point conversions. The file extension, in this case .gsb, should be left
off the entry in the area.ini file.

The following copyright information was included with the Canadian
National Transformation software package:

\"Produced under licence from Her Majesty the Queen in Right of Canada,
represented by the Minister of Natural Resources\"

\"Software based on the National Transformation Version 2 developed by
Geodetic Survey Division, Geomatics Canada.\"

\"©1995. Her Majesty the Queen in Right of Canada, represented by the
Minister of Natural Resources.\"

**Model specific notes for NADCON NAD27 to NAD83 (NGS Version 2.10) and
NADCON NAD83 to HARN (NGS Version 2.10):**

NADCON is a datum transformation model for the conversion of point
coordinates from the NAD27 datum to the NAD83 datum, and vice versa, and
from the NAD83 datum to the state High Accuracy Reference Network
(HARN), and vice versa.

The NADCON model is public-domain software from the National Geodetic
Survey (NGS Version 2.10). This program is intended to be used to
transform latitude and longitude coordinate values between the North
American Datum of 1927 (NAD27) and the North American Datum of 1983
(NAD83), or vice versa, and between the North American Datum of 1983
(NAD83) and the High Accuracy Reference Network (HARN), or vice versa.
This model can also transform data originally expressed in old island
datums, such as exist in Alaska and Hawaii, into data referenced to
NAD83.

Data for the following areas are currently available from NGS and are
provided within GeoMedia.

Grid Files for Going between NAD27 and NAD83:

  ----------------------- ----------------------- -----------------------
  **Area**\               **Description**\        **File name**\

  Alaska\                 Alaska, including       alaska\
                          Aleutian Islands\       

  Alaska: St. George      Old island datum within stgeorge\
  Island\                 Alaska\                 

  Alaska: St. Lawrence    Old island datum within stlrnc\
  Island\                 Alaska\                 

  Alaska: St. Paul        Old island datum within stpaul\
  Island\                 Alaska\                 

  CONUS\                  Conterminous U.S.       conus\
                          (lower 48 states)\      

  Hawaiian Islands\       Old Hawaiian datum\     hawaii\

  Puerto Rico and V.I.\   Puerto Rico and Virgin  prvi\
                          Islands\                
  ----------------------- ----------------------- -----------------------

\

Data used in the above files for NADCON datum transformations is
selected on an area-by-area basis. For example, if you are performing a
datum transformation within the U.S., data contained in the conus file
is used in the transformation. However, the island datums of Alaska (St.
Lawrence, St. George, and St. Paul) fall within the larger Alaska datum.
When a point being transformed from NAD27 to NAD83 falls within multiple
datums, the datum corresponding to the first file found in the list of
file names in the \"cssruntm\\cfg\\nadcon\\area.ini\" file is used. The
following is the delivered default file list in area.ini:

conus prvi stlrnc stgeorge stpaul alaska hawaii

In order to perform datum transformations for the three Alaska island
datums using the Alaska datum instead of the island datums, the alaska
entry would need to come before the island datum entries stlrnc,
stgeorge, and stpaul.

------------------------------------------------------------------------

**Note:** St. George Is. and St. Paul Is. are part of a region also
known as the Priblof Islands. Two separate datums, one for each island,
were available before NAD83. The old island datums are significantly
different from NAD27. Be sure that the input data is consistent with the
identified transformation data sets. The transformation of misidentified
data can result in very large errors on the order of hundreds of meters.

------------------------------------------------------------------------

Grid Files for Going between NAD83 and HARN:

  ----------------------------------- -----------------------------------
  **Area Description**\               **File name**\

  Alabama\                            alhpgn\

  American Samoa eastern islands\     eshpgn\

  American Samoa western islands\     wshpgn\

  Arkansas\                           arhpgn\

  Arizona\                            azhpgn\

  California above 37 deg. latitude\  cnhpgn\

  California below 37 deg. latitude\  cshpgn\

  Colorado\                           cohpgn\

  Florida\                            flhpgn\

  Georgia\                            gahpgn\

  Guam\                               guhpgn\

  Hawaii\                             hihpgn\

  Idaho -- Montana east of -113 deg.  emhpgn\
  longitude\                          

  Idaho -- Montana west of -113 deg.  wmhpgn\
  longitude\                          

  Illinois\                           ilhpgn\

  Indiana\                            inhpgn\

  Iowa\                               iahpgn\

  Kansas\                             kshpgn\

  Kentucky\                           kyhpgn\

  Louisiana\                          lahpgn\

  Maine\                              mehpgn\

  Maryland-Delaware\                  mdhpgn\

  Michigan (except Isle Royale)\      mihpgn\

  Minnesota\                          mnhpgn\

  Mississippi\                        mshpgn\

  Missouri\                           mohpgn\

  Nebraska\                           nbhpgn\

  Nevada\                             nvhpgn\

  New England (CT, MA, NH, RI, VT)\   nehpgn\

  New Jersey\                         njhpgn\

  New Mexico\                         nmhpgn\

  New York\                           nyhpgn\

  North Dakota\                       ndhpgn\

  Ohio\                               ohhpgn\

  Oklahoma\                           okhpgn\

  Puerto Rico-Virgin Islands\         pvhpgn\

  South Dakota\                       sdhpgn\

  Tennessee\                          tnhpgn\

  Texas east of --100 deg. longitude\ ethpgn\

  Texas west of --100 deg. longitude\ wthpgn\

  Utah\                               uthpgn\

  Virginia\                           vahpgn\

  Washington-Oregon\                  wohpgn\

  West Virginia\                      wvhpgn\

  Wisconsin\                          wihpgn\

  Wyoming\                            wyhpgn\
  ----------------------------------- -----------------------------------

The area.ini file for the NAD83 to HARN datum transformation is
\"cssruntm\\cfg\\harn\\area.ini\". The default file list is
alphabetical. Because many regions overlap, you may need to rearrange
the list to ensure that the desired region is being used for your area.
Note that the HARN files for American Samoa and Guam are an exception to
the general application of the NAD83 to HARN datum transformation, in
that these grid files transform directly from the old island datum
(American Samoa 1962 or Guam 1963) to the NAD83 HARN datum (the original
NAD83 datum was never applied to American Samoa or Guam).

The accuracy of the transformations should be viewed with some caution.
At the 67-percent confidence level, this method introduces approximately
0.15 meter uncertainty within the conterminous United States, 0.50 meter
uncertainty within Alaska, 0.20 meter uncertainty within Hawaii, and
0.05 meter uncertainty within Puerto Rico and the Virgin Islands. In
areas of sparse geodetic data coverage, NADCON may yield less accurate
results, but seldom in excess of 1.0 meter. Transformations between
NAD83 and States/Regions with High Accuracy Reference Networks (HARNs)
introduce approximately 0.05 meter uncertainty. Transformations between
old datums (NAD27, Old Hawaiian, Puerto Rico, and so forth) and HARN
could combine uncertainties (for example, NAD27 to HARN equals 0.15m +
0.05m = 0.2m). In near offshore regions, results will be less accurate,
but seldom in excess of 5.0 meters. Farther offshore NAD27 was
undefined. Therefore, the NADCON computed transformations are
extrapolations and no accuracy can be stated.

------------------------------------------------------------------------

**Note:** NADCON cannot improve the accuracy of data. Stations that are
originally third-order will not become first-order stations. NADCON is
merely a tool for transforming coordinate values between datums.

------------------------------------------------------------------------

Remember, this program is based exclusively upon data within the
official National Geodetic Reference System (NGRS). Data originating
from stations not part of this official reference may not be compatible.
Be sure that the data to be transformed is actually referenced to the
NGRS.

The following NADCON disclaimer is published by the National Geodetic
Survey as part of the public domain software package:

**Disclaimer**

The attendant software and any associated data were developed for use by
the National Ocean Service under controlled conditions of software
maintenance, input quality, processing configurations, and output data
utilization. Any use of this software by other than the National Ocean
Service would be under conditions not necessarily subject to such
control. Therefore, the National Ocean Service makes no warranties,
expressed or implied, concerning the accuracy, completeness,
reliability, or suitability for any particular purpose of the
information and data contained in or generated by this software or
furnished in connection therewith. Furthermore, the National Ocean
Service assumes no liability associated with the use of such software,
information, and data, and assumes no responsibility to maintain them in
any manner or means. Any exceptions to these conditions of release must
be formally established through negotiated agreements with the National
Ocean Service.

Since this software and associated information and data were developed
and compiled with U.S. Government funding, no proprietary rights may be
attached to them, nor may they be sold to the U.S. Government as part of
any procurement of ADP products or services.

**Model specific notes for the NGA Earth Gravity Model:**

The NGA Earth Gravity Model (EGM96) model is a datum transformation
model for the conversion of elevation (height) values between the EGM96
(orthometric) and Ellipsoid (geometric) vertical datums, based upon
interpolation in a grid file using WGS84 geographic coordinates. This
model uses algorithms found in the National Geospatial Intelligence
Agency (NGA) public-domain \"INTPT\" executable. Comments in the source
give original credit for the program to Professor Richard H. Rapp of The
Ohio State University. The ASCII grid file published by NGA has been
converted into a binary format and is delivered with the product in the
\"cssruntm\\cfg\\EGMGeoid\" folder. The \"area.ini\" file in this folder
references the binary grid file. NGA publishes the following disclaimer,
which was worded when they were known as NIMA:

**Disclaimer of Liability**

With respect to documents and products available from this server,
neither the United States Government nor the National Imagery and
Mapping Agency nor any of their employees, makes any warranty, express
or implied, including the warranties of merchantability and fitness for
a particular purpose, or assumes any legal liability or responsibility
for the accuracy, completeness, or usefulness of any information,
apparatus, product, or process disclosed, or represents that its use
would not infringe privately owned rights.

**Model specific notes for the GEOID (NGS Hybrid Geoid) Model:**

The GEOID (NGS hybrid geoid) model is a datum transformation model for
the conversion of elevation (height) values between the North American
Vertical Datum 1988 (orthometric) and Ellipsoid (geometric) vertical
datums, based upon interpolation in a grid file using NAD83 geographic
coordinates. This model uses algorithms found in the National Geodetic
Survey (NGS) public-domain \"intg\" executable. You must obtain the
desired .bin binary grid files from NGS (they are available from their
web site), place them in the \"cssruntm\\cfg\\NGSGEOID\" folder, and
edit the \"area.ini\" file found in that folder so that it contains the
names of the binary grid files (with no path). NGS publishes .bin files
for the conterminous USA for the GEOID03 model. Grid files for other
regions (Alaska, Hawaii, Puerto Rico and U.S. Virgin Islands) published
for the GEOID99 model may also be loaded to this folder and used
concurrently with the GEOID03 files. The \"intg\" source contains the
following disclaimer:

**Disclaimer**

This program and supporting information is furnished by the government
of the United States of America, and is accepted and used by the
recipient with the understanding that the United States government makes
no warranties, express or implied, concerning the accuracy,
completeness, reliability, or suitability of this program, of its
constituent parts, or of any supporting data. The government of the
United States of America shall be under no liability whatsoever
resulting from any use of this program. This program should not be
relied upon as the sole basis for solving a problem whose incorrect
solution could result in injury to person or property. This program
\[intg\] is property of the government of the United States of America.
Therefore, the recipient further agrees not to assert proprietary rights
therein and not to represent this program to anyone as being other than
a government program.

By inclusion of the intg algorithms in GeoMedia software Intergraph
asserts no proprietary rights on the algorithms used by our NGS GEOID
and NGS USGG implementations which are based upon the intg algorithms,
and furthermore acknowledges intg as a government program.

**Model specific notes for the USGG (NGS Gravimetric Geoid) Model:**

The USGG (NGS gravimetric geoid) model is a datum transformation model
for the conversion of elevation (height) values between the United
States Gravimetric Geoid (orthometric) and Ellipsoid (geometric)
vertical datums, based upon interpolation in a grid file using NAD83
geographic coordinates. This model uses algorithms found in the National
Geodetic Survey (NGS) public-domain \"intg\" executable. You must obtain
the desired .bin binary grid files from NGS (they are available from
their web site), place them in the \"cssruntm\\cfg\\NGSUSGG\" folder,
and edit the \"area.ini\" file found in that folder so that it contains
the names of the binary grid files (with no path). NGS publishes .bin
files for the conterminous USA for the USGG 2003 model. Note that the
disclaimer information found above for the NGS GEOID geoid undulation
model applies to the NGS USGG geoid undulation model also.

**Automatic Datum Transformations within the CoordSystemsMgr object:**

When building **AltCoordSystemPaths** within a **CoordSystemsMgr**
object, one or more **DatumTransformation** objects may be automatically
built. The algorithm for automatically building these datum
transformations is controlled by the file \"cssruntm\\cfg\\autodt.ini\".
This file is well documented, and can be modified by the user.
