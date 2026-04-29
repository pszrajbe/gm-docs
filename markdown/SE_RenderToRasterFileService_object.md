# RenderToRasterFileService

### Description

**RenderToRasterFileService** receives inputs from the application, and
exports the RAD graphics and SmartFrames of the selected layout sheet in
a layout window to an external image file. Format conversion is done if
the image is saved as a file whose format is not BMP.

This service provides a way to generate a portable product of a map. The
output image can be reused by most popular image software products.

This service can act as an alternative to printing a layout window. Due
to the limitations of some printers and drivers, directly printing to a
plotter may not create the correct output (for example, transparency
problems with ps drivers or pattern filling with some of HP drivers) as
the user expects. However, a single image (that is, the output of this
service) generally can be correctly printed by all plotters.

The inputs the caller must provide include the dispatch of a display,
the filename of the output image, the format of the image, and the
expected resolution, keeping in mind the following:

- Display can be a GeoMedia sheet, a RAD sheet, or a RAD sheet window.
- Output file formats include Bitmap, JPEG (JFIF), PNG, TIFF, TIFF Group
  4, TIFF Compressed, and JP2.
- 24-bit (true color) and 1-bit (binary) images are supported. The
  binary output is only available for TIFF Group 4 output file format.
  For binary output, any non-white color value (RGB=255,255,255) results
  in a black pixel.
- Resolution can be set to any positive integer value representing dpi
  (dots per inch). Common resolutions provided in the user interface
  include 72dpi, 100dpi, 200dpi, 300dpi, or 600dpi. If the output file
  format is TIFF Group 4, the resolution can be set up to 4,000 dpi.

The output of **RenderToRasterFileService** is an image file with the
user-specified file name, format, and resolution.

### Remarks

When an error occurs, an exception is raised. The table below lists the
possible error numbers and their descriptions.

  ---------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Error code**   **Description**
  0x80050501       No error detected.
  0x80050502       Failed to retrieve the dispatch of input display. Verify that the input display is a GeoMedia sheet, RAD sheet, or a RAD sheet Window.
  0x80050503       An \'out of memory\' error has occurred. The layout sheet cannot be exported. Close other applications and/or reduce the sheet resolution.
  0x80050504       Failed to create a background bitmap due to insufficient resources. The layout sheet cannot be exported. Close other applications and/or reduce the sheet resolution.
  0x80050505       Failed to create a buffer for data conversion due to insufficient available memory. The layout sheet cannot be exported. Close other applications and/or reduce the sheet resolution.
  0x80050506       The requested output image format is not supported. Verify that the format is JPEG, JPEG2000, TIFF, PNG, or Bitmap.
  0x80050507       Failed to generate the image file. Verify that the destination disk has sufficient space.
  0x80050508       The requested output image resolution is not supported. Verify that the resolution is greater than 0.
  0x80050509       The requested output image dimension is not supported. For a JPEG (JFIF) image, the width and the height of the image cannot exceed 65535 in pixel units. Reduce the sheet size or the output resolution.
  0x8005050A       The requested output image orientation is not supported. Verify that the orientation is row major or column major.
  ---------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
