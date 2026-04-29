# ImportLayout Method

::: {align="left"}
  --
  --
:::

Description

The ImportLayout method performs an import by adding external files to
the workspace. This method supports the following import of files:

     - Layout template files (.glt) created using GeoMedia 4.0 (or
above)

     - Layout Sheet files (.gls) created using GeoMedia 4.0 (or above)

     - Drawing files (.igr) created using GeoMedia 2.0 or 3.0

     - Template files (.igt) created using GeoMedia 2.0 or 3.0

Some differences in importing these file types should be noted:

     - Adding .glt files imports a single sheet per drawing, importing
the 2D graphics and including the associated empty smartframes.

     - Adding .igr or .igt files imports mutiple sheets per drawing and
all of the 2D graphics.

     - Adding .gls files imports a single sheet per drawing, importing
the 2D graphics and including the associated smartframes (with embedded
data).

Syntax

[object]{.variable}.[ImportLayout*(Filename([\[bSuppressMsg\]]{.variable})*]{.label}

  -------------- ----------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter      Data Type   Description
  Filename       String      Required. This parameter must be defined and contain one of the supported file types.
  bSuppressMsg   VARIANT     Optional. This parameter defaults to False. If False, it displays prompts to determine an action in the case of name conflicts. If True, the conflicting sheets are not overwritten.
  -------------- ----------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Remarks

Any graphics, such as map, legend, north arrow, or scale bar, found in
the .igr or .igt files are ignored.

Any graphics, such as map, legend, north arrow, or scale bar, found in
.gls files are included.

Note: SmartFrames that are used to contain these graphics are imported
as a point of reference so that associated GeoMedia smartframes can be
placed.
