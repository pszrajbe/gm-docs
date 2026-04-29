##### MFXyzCollision Enumeration (Keigan Grid) {#t382890 .heading5}

The
[Collision](collision_kg_translatorlibs_mfxyzobject_p.htm "Collision Property (MFXyz - Keigan Grid)"){#h386435
.jumptemplate target="_self"} property of the
[MFXyz](mfxyz.htm "MFXyz Object (Keigan Grid)"){#h385997 .jumptemplate
target="_self"} object is of type MFXyzCollsion. The enumeration
specifies how the cell data value is determined when the same coordinate
pair occurs more than once in the input .xyz file--- in other words,
when the same point is recorded more than once in the data file.

*mfAdd*

The cell data value is equal to the sum of the Z values for all
occurrences of the same coordinate pair.

*mfReplace*

The cell data value is equal to the last encountered Z value for all
occurrences of the same coordinate pair.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
