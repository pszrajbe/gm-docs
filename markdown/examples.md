## Example XML Files {#t158724 .heading2}

### Example Application Command XML File {#example-application-command-xml-file .heading3}

This example shows multiple application commands included within a
single XML file.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}You can have multiple XML files and
each file may contain a single application command or multiple
application commands

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}The folder that contains the
application command file(s) must contain only application command XML
files.  All .xml *file*s found in this folder will be assumed to be
application command XML files and will be processed as such. If the
folder contains .*xml* files that are not application command XML files,
unpredictable results can occur.

`<?xml version="1.0" encoding="UTF-8"?>`{.monospace}\
`<ApplicationCommands xmlns="http://www.intergraph.com/GeoMedia/appcmd"`{.monospace} \
 ` xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" version="1.0">`{.monospace}\
 ` <ApplicationCommand>`{.monospace}\
   ` <ProgID>GeoMediaCommand.Sample1</ProgID>`{.monospace}\
   ` <DllName>Sample1.dll</DllName>`{.monospace}\
   ` <BitmapRootFileName> </BitmapRootFileName>`{.monospace}\
   ` <Description>Sample1-D</Description>`{.monospace}\
   ` <Tooltip>Sample1-T</Tooltip>`{.monospace}\
   ` <EnableMask>2048</EnableMask>`{.monospace}\
   ` <IsModal>1</IsModal>`{.monospace}\
   ` <ModelessCommandPriority>NotAMapViewListener</ModelessCommandPriority>`{.monospace}\
   ` <ModelessListenerMask>0</ModelessListenerMask>`{.monospace}\
 ` </ApplicationCommand>`{.monospace}\
 ` <ApplicationCommand>`{.monospace}\
   ` <ProgID>GeoMediaCommand.Sample2</ProgID>`{.monospace}\
   ` <DllName>Sample2.dll</DllName>`{.monospace}\
   ` <BitmapRootFileName>S2</BitmapRootFileName>`{.monospace}\
   ` <Description>Sample2-D</Description>`{.monospace}\
   ` <Tooltip>Sample2-T</Tooltip>`{.monospace}\
   ` <EnableMask>0</EnableMask>`{.monospace}\
   ` <IsModal>1</IsModal>`{.monospace}\
   ` <ModelessCommandPriority>NotAMapViewListener</ModelessCommandPriority>`{.monospace}\
   ` <ModelessListenerMask>0</ModelessListenerMask>`{.monospace}\
 ` </ApplicationCommand>`{.monospace}\
 ` <ApplicationCommand>`{.monospace}\
   ` <ProgID>GeoMediaCommand.Sample3</ProgID>`{.monospace}\
   ` <DllName>Sample3.dll</DllName>`{.monospace}\
   ` <BitmapRootFileName>S3</BitmapRootFileName>`{.monospace}\
   ` <Description>Sample3-D</Description>`{.monospace}\
   ` <Tooltip>Sample3-T</Tooltip>`{.monospace}\
   ` <EnableMask>0</EnableMask>`{.monospace}\
   ` <IsModal>1</IsModal>`{.monospace}\
   ` <ModelessCommandPriority>NotAMapViewListener</ModelessCommandPriority>`{.monospace}\
   ` <ModelessListenerMask>0</ModelessListenerMask>`{.monospace}\
   ` </ApplicationCommand>`{.monospace}\
 ` <ApplicationCommand>`{.monospace}\
   ` <ProgID>GeoMediaCommand.Sample4</ProgID>`{.monospace}\
   ` <DllName>Sample4.dll</DllName>`{.monospace}\
   ` <BitmapRootFileName>S4</BitmapRootFileName>`{.monospace}\
   ` <Description>Sample4-D</Description>`{.monospace}\
   ` <Tooltip>Sample4-T</Tooltip>`{.monospace}\
   ` <EnableMask>0</EnableMask>`{.monospace}\
   ` <IsModal>1</IsModal>`{.monospace}\
   ` <ModelessCommandPriority>NotAMapViewListener</ModelessCommandPriority>`{.monospace}\
   ` <ModelessListenerMask>0</ModelessListenerMask>`{.monospace}\
 ` </ApplicationCommand>`{.monospace}\
 ` <ApplicationCommand>`{.monospace}\
   ` <ProgID>GeoMediaCommand.Sample5</ProgID>`{.monospace}\
   ` <DllName>Sample5.dll</DllName>`{.monospace}\
   ` <BitmapRootFileName>S5</BitmapRootFileName>`{.monospace}\
   ` <Description>Sample5-D</Description>`{.monospace}\
   ` <Tooltip>Sample5-T</Tooltip>`{.monospace}\
   ` <EnableMask>0</EnableMask>`{.monospace}\
   ` <IsModal>1</IsModal>`{.monospace}\
   ` <ModelessCommandPriority>NotAMapViewListener</ModelessCommandPriority>`{.monospace}\
   ` <ModelessListenerMask>0</ModelessListenerMask>`{.monospace}\
 ` </ApplicationCommand>`{.monospace}\
`</ApplicationCommands>`{.monospace}

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- You can validate the syntax of individual XML files by opening them in
  Internet Explorer.
- Review all your XML files to ensure that they are correct and are
  consistent with one another. For example, check to ensure that the
  ProgIDs in your menu and toolbar XML files match the ProgIDs in your
  application command XML file(s).
- The syntax to place an ampersand in a menu XML file to designate a
  keyboard shortcut is \"\&amp;\".  For example, \&amp;File would result
  in **F**ile being displayed on your menu.
