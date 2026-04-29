# CSVerticalDatum Constants

### Description

The **CSVerticalDatumConstants** enumeration is used with the
**GeogSpace.VerticalDatumVal**,
**DatumTransformation.ForwardInputSpaceVerticalDatumVal**, and
**DatumTransformation.ForwardOutputSpaceVerticalDatumVal** properties as
the list of available vertical datums. The enumeration\'s values may
also be used to interpret the VerticalDatum field of the GCoordSystem
table within the GDO schema.

  -------------------------- ----------- ------------------------------------------------------------------------------------------
  **Constant**               **Value**   **Meaning**
  ***csvdUserDefined***      0           User-defined. Implies orthometric vertical reference.
  ***csvdNGVD29***           1           National Geodetic Vertical Datum 1929. Implies orthometric vertical reference.
  ***csvdNAVD88***           2           North American Vertical Datum 1988. Implies orthometric vertical reference.
  ***csvdAHD71***            3           Australian Height Datum 1971. Implies orthometric vertical reference.
  ***csvdIGLD55***           4           International Great Lakes 1955. Implies orthometric vertical reference.
  ***csvdONTGL***            5           Ordnance Newlyn Third Geodetic Leveling. Implies orthometric vertical reference.
  ***csvdTsingtao***         6           Tsingtao. Implies orthometric vertical reference.
  ***csvdUELN55***           7           United European Leveling Network 1955. Implies orthometric vertical reference.
  ***csvdUELN73***           8           United European Leveling Network 1973. Implies orthometric vertical reference.
  ***csvdUELN7381***         9           United European Leveling Network 1973-1981. Implies orthometric vertical reference.
  ***csvdCVR28***            10          Canadian Vertical Reference 1928. Implies orthometric vertical reference.
  ***csvdUELN9598***         11          United European Leveling Network 1995-1998. Implies orthometric vertical reference.
  ***csvdIGLD85***           12          International Great Lakes 1985. Implies orthometric vertical reference.
  ***csvdUnspecified***      14          Unspecified. Implies unspecified vertical reference.
  ***csvdEllipsoid***        101         Height above an ellipsoid. Implies geometric vertical reference.
  ***csvdEGM***              102         NGA Earth Gravitational Model (currently EGM96). Implies orthometric vertical reference.
  ***csvdNGSGravimetric***   103         United States Gravimetric Geoid 2009. Implies orthometric vertical reference.
  ***csvdNZVD2009***         104         New Zealand Vertical Datum 2009
  ***csvdBrazilImbituba***   105         Brazilian Vertical Datum (Imbituba)
  ***csvdDHHN92***           106         Deutsches Haupthöhennetz 1992 (DHHN92)
  ***csvdRH00***             107         RH 00
  ***csvdRH70***             108         RH 70
  ***csvdRH2000***           109         RH 2000
  ***csvdEVRF2000***         110         European Vertical Reference Frame 2000
  ***csvdEVRF2007***         111         European Vertical Reference Frame 2007
  ***csvdJSLD1949***         112         Japanese Standard Leveling Datum 1949
  ***csvdAlicante***         113         Alicante
  ***csvdCascais***          114         Cascais
  -------------------------- ----------- ------------------------------------------------------------------------------------------
