# Developer Impacts

This section outlines potential developer impacts for custom commands
and standalone applications built on GeoMedia components for the 2023
(16.8) release.

- In the previous and current releases, we have endeavored to provide
  greater consistency within pipes, specifically in the behaviors and
  results from the API. Most of those changes are internal, but they can
  manifest themselves to client software. The following semantic changes
  have occurred in pipes with this release, that may cause application
  software to fail:
  - You may see corrections in the results from the Status property of
    the Notification extension. In some cases, you may get an Open
    status when the extension may have previously indicated that it was
    Closed or vice versa.

  <!-- -->

  - Those changes to get consistent results for the Status property on
    the Notification extension also impact when properties on a pipe can
    be changed. The pipe must be in an uninitialized state (when the
    pipe has been created) or in a closed state to edit pipe properties.
    If your application attempts to set properties on a pipe that is in
    an open state, it will fail.

  <!-- -->

  - In the past extensions were not delegated properly to their inputs.
    In some cases, they should have been delegated and in other cases,
    they should not have been. In this release we have imposed
    consistency in the delegation of extension requests. An extension
    request that previously returned an object may not return one now,
    and an extension request that previously failed may now return an
    object. Also note that extension requests can be affected by the
    state of the pipe (Closed or Open) and as a result may fail where it
    succeeded in the past or succeed where it failed in the past. . A
    common example is to request the "OriginatingPipe" extension on a
    pipe that is not an OriginatingPipe, such as one attached to a
    LegendEntry. This is not a suitable practice because the input
    recordset for a LegendEntry may have any number of originating
    recordsets. See API documentation for the PipeTraversal object for
    information on how to find the pipe name, input recordsets, and
    originating recordsets for any recordset or pipe.

  <!-- -->

  - The consistency imposed for extensions as indicated above also
    applies to the properties of the ExtendedPropertySet extensions.
    They now properly delegate and are available when the pipe is in the
    proper state.
- In the Advanced Feature Model as a part of the Association Role Class
  there were two properties that represented the same thing and only one
  was being used. As a result, the gmarcProperties property has been
  removed.
- Although not an impact to coding, it is worth mentioning that the
  security of our components continues to increase. The product executes
  deeper security checks, has added digital signing to all components
  created by our development teams, and has sought to reduce all
  internal and 3rd Party security risks.
- Another change in behavior that should not impact developers but is
  worth mentioning, is the change for many read/write data servers to
  support notification within the session of GeoMedia even when the
  server does not have the GeoMedia metadata tables for modification
  logging.

There are no other known impacts, but look in the What's New section for
new capabilities added to this release.

# 2022 Release Developer Impacts

This section outlines potential developer impacts for custom commands
and standalone applications built on GeoMedia components for the 2022
(16.7) release.

- A map viewing tracker command is automatically launched at startup and
  runs continuously during the GeoMedia session. Its job is to interpret
  mouse wheel (middle mouse button) events in order to provide a
  built-in zoom and pan capability during the lifetime of all modeless
  commands. This new behavior may impact modeless commands which already
  implement special logic for mouse wheel events. In order to avoid
  unexpected map view extent changes for the user while operating the
  mouse wheel within such a command, this behavior may be turned on and
  off through API. For more information, see the discussion on modeless
  commands in the help topic "Command Classification" in the GeoMedia
  Command Wizard Help.
- Extensions on pipes were not behaving consistently. In some cases the
  pipe extensions were being delegated to their input when they should
  have failed. Changes have been made to resolve some of these problems;
  however, other changes have not been made yet to minimize the impact.
  Be aware that in a future release the PipeName extension will no
  longer be delegated in the pipes. The act of this future change will
  result in potential failures to the pipes GetExtention method.
- The RecordCount property of a recordset should not be used to
  determine if records exist or not in future releases. Although the
  behavior is defined in the documentation correctly, the results in the
  OriginatingPipe are not consistent with this definition. In a future
  release it will be put in line with the definition in the
  documentation.
- Although not visible in the API documentation for the BufferPipe, the
  InputRecordset property was inconsistently defined such that it was
  GRecordset\*\*. As an input property it should not be referenced as
  "\*\*", but rather as "\*". Depending on the type of software used for
  this, you may or may not be impacted.
- Although there are no anticipated code impacts for this, there have
  been significant changes in the pipe behaviors to pull metadata and
  data as lazily as possible. This may result in lag times moving from
  one location in your process to a new location.
- The ExportToSQLServerService object has removed the
  TargetSQLServerVersion and added three new properties.
- When creating a Coordinate System definition from scratch, the default
  vertical datum is now "User-defined (non-standard)" rather than EGM96,
  so that later use of the Coordinate System, especially for a 2D
  coordinate system definition, is not mistakenly compromised by
  declaration of an incorrect vertical datum.

There are no other known impacts, but look in the What's New section for
new capabilities added to this release.

# 2020 Release Developer Impacts

This section outlines potential developer impacts for custom commands
and standalone applications built on GeoMedia components for the 2020
(16.6) release. With this release, GeoMedia has been upgraded to use of
Visual Studio 2017. Application software based on GeoMedia objects must
be rebuilt for compatibility with GeoMedia Desktop.

- The managed components of GeoMedia are built against the 4.7.2 .NET
  Framework. As a result, the components that are built on top of them
  are required to update their C#, VB.net and managed VC++ components to
  be targeted to the .NET Framework 4.7.2 or higher and then be rebuilt.
  A side effect of not doing this is that managed content will not be
  found due to incompatible frameworks.
- The VC++ components of GeoMedia are built against the Microsoft VC++
  141 runtime components. As a result, the components that are built on
  top of them may be required to be updated to the same runtimes and
  then be rebuilt.

There are no other known impacts, but look in the What's New section for
new capabilities added to this release.

# 2018 Release Developer Impacts

This section outlines potential developer impacts for custom commands
and standalone applications built on GeoMedia components for the 2019
(16.6) release. The two specific areas of impact are Coordinate Systems
and Raster shared components.

With this release a fundamental change has been made in how components
that have historically been shared by multiple Hexagon Products are
deployed. With previous releases such components were shared in common
repositories provided by Microsoft. Because the single shared copy of
each component was used at runtime by all products, each product was at
risk when one product line delivered a newer version of the shared
component with which other products had not been tested. Product install
and uninstall consequences were also apparent.

Beginning with the 2018 release, these components are still used in
common by each product, but each product deploys them privately --
meaning that only that product knows about the specific version of these
common components delivered with the product. This change results in
impacts to application developers that could not be avoided, though it
is minimal in most cases.

The following is a list of the changes required for specific types of
custom application software.

## General Updates

The first thing to note is that components that were referenced from
locations under "C:\\Program Files (x86)\\Common Files\\Intergraph" have
been repositioned to a new version-less location. For example,
Coordinate Systems content was referenced in the 2016 release from:

      C:\\Program Files (x86)\\Common Files\\Intergraph\\Coordinate
Systems\\3.0\\Program\\\...

...but is now referenced from a new common GeoMedia location:

      C:\\Program Files (x86)\\Common
Files\\Intergraph\\GeoMedia\\Program\\PrivateAssemblies

The benefits of this new location are that all previous locations
(multiple) have been moved to a single location; and since the location
is version-less, future references should not have to be updated.

Also the namespace of the .net wrapper for the GMMapView ActiveX control
has changed from AxIntergraph.GeoMedia.MapviewLib.AxGMMapView to
AxIntergraph.GeoMedia.MapView.AxGMMapView.

## Categorized Updates

Add-on commands using the shared components:

1.  COM-based add-on commands should not be impacted and no rebuild is
    required; however, we recommend rebuilding.
2.  .NET-based add-on commands must be rebuilt and references must be
    updated to the latest versions of the shared components. The shared
    components can be found in:
    - C:\\Program Files (x86)\\Common
      Files\\Intergraph\\GeoMedia\\Program\\PrivateAssemblies

Standalone applications using the shared components:

1.  In general, the path environment variable or app paths registry
    entry must include the following paths to run standalone
    applications (depending on the components being used). Note that
    only the shared components path is new to this requirement.
    - C:\\Program Files (x86)\\Common
      Files\\Intergraph\\GeoMedia\\Program
    - C:\\Program Files (x86)\\Common
      Files\\Intergraph\\GeoMedia\\Program\\PrivateAssemblies
    - C:\\Program Files (x86)\\Hexagon\\GeoMedia Professional\\Program
2.  COM-based applications should not be impacted in most situations and
    no rebuild is required (given the paths noted above have been
    added), but it is recommended. However, if the application is
    calling COM objects which may in turn call .NET objects, then a
    config file with a probing directory may be needed to address the
    loading context.
3.  .NET-based applications require a means to resolve the loading of
    other .NET assemblies. Since GeoMedia decided to deliver most of
    their assemblies using a private deployment strategy, assemblies
    cannot be found unless they are in the same folder as the
    application, or one of two other strategies is applied to find the
    assemblies:
    - **Codebases or Probing**\
      The following are the steps needed to add probing lookup to your
      application. To use probing to find other assemblies two things
      need to happen. First the probing folders need to exist underneath
      the application executable folder. You can accomplish this by
      creating junction points to needed folders. The following is an
      example of how to create a couple of junction points (also called
      symbolic links).\
      \
        cd \[ApplicationsExecutableDirectory\]\
        mklink /j SharedAssemblies "C:\\Program Files (x86)\\Common
      Files\\Intergraph\\GeoMedia\\Program\\PrivateAssemblies"\
        mklink /j PublicAssemblies "C:\\Program Files (x86)\\Common
      Files\\Intergraph\\GeoMedia\\Program"\
      \
      The Second change for probing is to add to the application
      configuration file information about the probing sub folders. An
      example segment from a configuration file that corresponds to the
      junction points created above is:\
      \
        \<runtime\>\
          \<assemblyBinding
      xmlns=\"urn:schemas-microsoft-com:asm.v1\"\>\
            \<probing
      privatePath=\"SharedAssemblies;PublicAssemblies\"/\>\
          \</assemblyBinding\>\
        \</runtime\>\
      \
      For more information on codebases and probing please refer to
      online Microsoft documentation.\
      \
    - **Assembly Resolving**\
      Another way of resolving assemblies in your application can be
      done through code. This is achieved by using the assembly resolve
      event of the application. GeoMedia delivers a component that can
      be used to resolve .NET assemblies and add paths for Native C++
      look-up. The following explains the process for using this
      component.\
      \
      - First, copy the AssemblyResolver.dll and AssemblyResolver.config
        files from the shared components location ("C:\\Program Files
        (x86)\\Common
        Files\\Intergraph\\GeoMedia\\Program\\PrivateAssemblies") to the
        application's executable directory.
      - Second, edit the AssemblyResolver.config file to remove the
        content between the AssemblyPaths tags and put in its place the
        following items:
        -   \<AssemblyPath Path=\"C:\\Program Files (x86)\\Common
          Files\\Intergraph\\GeoMedia\\Program\"/\>
        -   \<AssemblyPath Path=\" C:\\Program Files (x86)\\Common
          Files\\Intergraph\\GeoMedia\\Program\\PrivateAssemblies \"/\>
        -   \<AssemblyPath Path=\"C:\\Program Files
          (x86)\\Hexagon\\GeoMedia Professional\\Program\"/\>
      - Third, in the application add a reference to the
        AssemblyResolver.dll.
      - Fourth, in the application initialization, add a call to:\
          Intergraph.Support.AssemblyResolver.HookAssemblyResolver();
      - Lastly, in the application destructor, add a call to:\
          Intergraph.Support.AssemblyResolver.UnHookAssemblyResolver();\
        \

      Note that the AssemblyResolver.dll and AssemblyResolver.config
      files need to be delivered with the application. One further note
      of caution, the assembly resolution process loads the assemblies
      into the load-from context. As such content in the default context
      of the application cannot use secondary content loaded in the
      load-from context. If your application needs to use content that
      is used by the load-from context assemblies, there could be
      problems. The "Codebases or Probing" approach is the safest and
      preferred approach.

## Prior to the 2018 Release Developer Impacts

For tips on how to program against the GeoMedia Object when using
events, see [Event Processing](EventProcessing.htm).

With the release of GeoMedia 2015, there are a few developer impacts for
those creating add-on commands and standalone applications. The first
impact to note is that GeoMedia has been built with Visual Studio 2013.
We have targeted our .NET components to be .NET 4.0 framework compatible
which should remove any .NET developer impacts. However, for C++ coders
we are using the Visual Studio 2013 runtimes. Please refer to
Microsoft's website for possible compatibility issues between runtime
environments.

The second change to the underlying environment was to utilize a more
common implementation of our coordinate system platform. Although
everything in this platform is the same (with the exception of items
noted below), it provides a much more .NET friendly API for those
developers that would like to convert their existing code. The existing
.NET interfaces will continue to be supported, but they will be
deprecated over time in lieu of the new interfaces. The following
sections describe the process of converting existing coordinate system
content to the new platform.

## VB6 Considerations

### Updating the VB6 Project Files

Make the following changes to the VB6 project references in the .vbp
files:

1.  Change PCSS.tlb references to CCSCSServices.tlb.You can use the
    following search and replace logic.
    - Replace lines containing the following string:\
          Reference=\*\\G{7D377100-8137-11D0-91C4-08003601E0C4} ...\
    - With:\
          Reference=\*\\G{52D9B556-6A40-47A6-9E1A-B0DD9ED1EA37}#1.2#0#C:\\Program
      Files (x86)\\Common Files\\Intergraph\\Coordinate Systems\
           SDK\\3.0\\Program\\x86\\CCSCSServices.tlb#Intergraph
      Coordinate Systems 3.0
2.  Change UserSuppliedTransformation.tlb references to
    CCSUserSuppliedTransformation.tlb.You can use the following search
    and replace logic.
    - Replace lines containing the following string:\
          Reference=\*\\G{2E440D50-75F5-11D3-BFBB-00104B36468E} ...\
    - With:\
          Reference=\*\\G{BC5EA723-B8E4-4549-9561-896A3B1060B5}#1.0#0#C:\\Program
      Files (x86)\\Common Files\\Intergraph\\Coordinate Systems\
          SDK\\3.0\\Program\\x86\\CCSUserSuppliedTransformation.tlb#Intergraph
      Coordinate Systems User-Supplied Transformation 1.0\
3.  Change DefCSF.ocx references to CCSDefCS.ocx. These references may
    occur in VB6 source code (.frm, etc.) as well as in the project file
    (.vbp). You can use the following search and replace logic.
    - Replace lines containing the following string (note that this item
      could be referenced in two different ways for the control and
      form; one is with quotes and one is without):\
          Object={F08AD9FE-B964-11CF-A19A-08003601D502} ...\
    - With:\
          Object={86D3CAE9-A304-4C8C-A886-6328C96837AD}#1.0#0;
      CCSDefCS.ocx\

### Updating the VB6 Source Code

The following changes should be made to the VB6 code base. In the places
where VB6 code has referenced Coordinate Systems Service objects using
an explicit library reference, the library reference must change to use
the new Common Coordinate Systems library name. For example:

- **PCSS**.CoordSystem replace with **CommonCoordSystems**.CoordSystem

In the places where VB6 code referenced program identifiers known as
PROGIDs, the following items need to be replaced with new references:

- **UnitAndFormatSpec** replace with
  **Intergraph.CCS.UnitAndFormatSpec**
- **GMRefSpaceMgr** replace with **Intergraph.CCS.RefSpaceMgr**
- **CoordSystem** replace with **Intergraph.CCS.CoordSystem**
- **DatumTransformation** replace with
  **Intergraph.CCS.DatumTransformation**
- **GMTransMgr** replace with **Intergraph.CCS.TransMgr**
- **GMAltCoordSystemPath** replace with
  **Intergraph.CCS.AltCoordSystemPath**
- **CoordSystemsMgr** replace with **Intergraph.CCS.CoordSystemsMgr**
- **UnitsOfMeasure** replace with **Intergraph.CCS.UnitsOfMeasure**
- **GeoMedia.LeastSquares** replace with **Intergraph.CCS.LeastSquares**

### Updating the VB6 Project Control References

Similarly, the typelib name has changed for the Define Coordinate System
Dialog Control, and references in .frm and .ctl source must also change
the version number encoded into the reference. Additionally, the form or
control should explicitly specify that the CCS dialog control is not
visible.

- Replace old .frm and .ctl source references bolded below:\
      Begin **DEFCOORDSYSTEMLib**.GMDefCoordSystem GMDefCoordSystem1\
          Left = 3630\
          Top = 2145\
          \_Version = **393216**\
          \_ExtentX = 952\
          \_ExtentY = 767\
          \_StockProps = 2\
      End\
- With bolded references:\
      Begin **CCSDefCoordSystem**.GMDefCoordSystem GMDefCoordSystem1\
          Left = 3630\
          Top = 2145\
          **Visible** = **0**\
          \_Version = **65536**\
          \_ExtentX = 952\
          \_ExtentY = 767\
          \_StockProps = 2\
      End\

## .NET Considerations

### Updating the .NET project files

The .NET code that references the PCSS interop will need to be changed
to reference the new interop assembly delivered with CCS.

#### For C# projects using direct interop references:

Where the .csproj directly references interop assemblies, the reference
changes for service objects is to remove **PCSS_tlb** as a reference and
add the **Intergraph.CoordSystems.Interop** assembly.

The full mapping list is:

- **AxDCSOCX1_ocx.dll** replace with
  **Intergraph.CoordSystems.AxControls.dll** (but see further
  explanation below)
- **DCSOCX1_ocx.dll** replace with
  **Intergraph.CoordSystems.Interop.Controls.dll**
- **PCSS_tlb.dll** replace with **Intergraph.CoordSystems.Interop.dll**
- **UserSuppliedTransformation_tlb.dll** replace with
  **Intergraph.CoordSystems.Interop.UserSuppliedTrans.dll**

#### For C# projects using indirect COM references:

Where the .csproj uses COMReference to reference the interop, the type
library name, guid, and version in the reference must all be updated.
For services objects, the .csproj entry

     \<COMReference Include=\"**PCSS**\"\>\
       \<Guid\>{**7D377100-8137-11D0-91C4-08003601E0C4**}\</Guid\>\
       \<VersionMajor\>**6**\</VersionMajor\>\
       \<VersionMinor\>**0**\</VersionMinor\>\
       \<Lcid\>0\</Lcid\>\
       \<WrapperTool\>primary\</WrapperTool\>\
       \<Isolated\>False\</Isolated\>\
     \</COMReference\>\

must be changed to:

     \<COMReference Include=\"**CommonCoordSystems**\"\>\
       \<Guid\>{**52D9B556-6A40-47A6-9E1A-B0DD9ED1EA37**}\</Guid\>\
       \<VersionMajor\>**1**\</VersionMajor\>\
       \<VersionMinor\>**2**\</VersionMinor\>\
       \<Lcid\>0\</Lcid\>\
       \<WrapperTool\>primary\</WrapperTool\>\
       \<Isolated\>False\</Isolated\>\
     \</COMReference\>\

### Updating the .NET source code

In the .NET code the name space for the PCSS components have changed
also. References that may have looked like **PCSS**.CoordSystem need to
be changed to **Intergraph.CoordSystems.Interop**.CoordSystem.

### The Define Coordinate System Dialog Control

Using a Windows Forms wrapper over the Define Coordinate System Dialog
Control is somewhat more complicated. In GeoMedia 2014 the delivered
wrapper for this control used interop objects as its currency for
Coordinate System and Units of Measure objects. Because the new
coordinate systems platform used by GeoMedia 2015 supplies a new Public
API .NET layer in addition to the interop layer, the Windows Forms
wrapper delivered with GeoMedia 2015 uses new Public API objects as its
currency for Coordinate System and Units of Measure objects. For this
reason, the delivered Windows Forms wrapper is not a simple and direct
replacement for the previous version. Sample code for using the new
wrapper is supplied below. Developers who wish to hold their code to
using only the interop objects still have the option to generate their
own Windows Forms wrapper.

#### Windows Forms wrapper using interop

C# projects in GeoMedia 2014 that generated their own Windows Forms
wrapper typically included these COMReference statements in their
.csproj:

     \<COMReference Include=\"**AxDEFCOORDSYSTEMLib**\"\>\
       \<Guid\>{**F08AD9FE-B964-11CF-A19A-08003601D502**}\</Guid\>\
       \<VersionMajor\>**6**\</VersionMajor\>\
       \<VersionMinor\>0\</VersionMinor\>\
       \<Lcid\>0\</Lcid\>\
       \<WrapperTool\>aximp\</WrapperTool\>\
       \<Isolated\>False\</Isolated\>\
     \</COMReference\>\
     \<COMReference Include=\"**DEFCOORDSYSTEMLib**\"\>\
       \<Guid\>{**F08AD9FE-B964-11CF-A19A-08003601D502**}\</Guid\>\
       \<VersionMajor\>**6**\</VersionMajor\>\
       \<VersionMinor\>0\</VersionMinor\>\
       \<Lcid\>0\</Lcid\>\
       \<WrapperTool\>tlbimp\</WrapperTool\>\
       \<Isolated\>False\</Isolated\>\
     \</COMReference\>\

These must be changed to:

     \<COMReference Include=\"**AxCCSDefCoordSystem**\"\>\
       \<Guid\>{**86D3CAE9-A304-4C8C-A886-6328C96837AD** }\</Guid\>\
       \<VersionMajor\>**1**\</VersionMajor\>\
       \<VersionMinor\>0\</VersionMinor\>\
       \<Lcid\>0\</Lcid\>\
       \<WrapperTool\>aximp\</WrapperTool\>\
       \<Isolated\>False\</Isolated\>\
     \</COMReference\>\
     \<COMReference Include=\"**CCSDefCoordSystem**\"\>\
       \<Guid\>{**86D3CAE9-A304-4C8C-A886-6328C96837AD**}\</Guid\>\
      \<VersionMajor\>**1**\</VersionMajor\>\
       \<VersionMinor\>0\</VersionMinor\>\
       \<Lcid\>0\</Lcid\>\
       \<WrapperTool\>tlbimp\</WrapperTool\>\
       \<Isolated\>False\</Isolated\>\
     \</COMReference\>\

#### Windows Forms wrapper using the new Public API

The following C# code snips illustrate invocation of the CCS control
using the delivered Windows Forms wrapper. Note that CoordSystem objects
from both the PIA assembly and the new .NET Public API assembly
(Intergraph.CoordSystems.dll) are used in this example. Typically, a
CoordSystem object retrieved from a GeoMedia document or service (such
as MeasurementService or ServerTransService) will be a PIA object. The
delivered AxWrapper for the Define Coordinate System Dialog Control
requires a Public API object. This code illustrates handling this
difference. The .csproj for the project should include direct .NET
references to the three assemblies seen in the opening "using"
statements.

` using Intergraph.CoordSystems.Interop; // PIA`\
`using Intergraph.CoordSystems.AxControls; // AxWrapper`\
`using CCS_NET = Intergraph.CoordSystems; // Public API Assembly`\
`…`\
`// Form instance data`\
`   CoordSystem _OutputCoordsystem = null; // PIA object to be edited/defined`\
`   AxCCSDefCoordSystem _DefineCoordSysDialog = null;`\
`…`\
`// Form load/initialization`\
`   // (Here _OutputCoordsystem might be initialized from document, csf, etc.)`\
`   // Create the control`\
`      _DefineCoordSysDialog = new AxCCSDefCoordSystem();`\
`      _DefineCoordSysDialog.CreateControl();`\
`…`\
`// On button-click to invoke Define CS Dialog Control`\
`   // UnitsOfMeasure reference is a Public API object cast to appropriate interface`\
`      ((IDefineCoordSystem)_DefineCoordSysDialog).UnitsOfMeasure =`\
`         (CCS_NET.IUnitsOfMeasure)new CCS_NET.UnitsOfMeasure();`\
`   // Control needs Public API CoordSystem object`\
`      CCS_NET.CoordSystem coordSystem = new CCS_NET.CoordSystem();`\
`   // If editing _OutputCoordsystem defined previously (from doc, etc.)`\
`   // then use it to seed the CS given to control`\
`      if (_OutputCoordsystem != null)`\
`      {`\
`         _OutputCoordsystem.CopyTo(coordSystem.InteropCoordSystem);`\
`      }`\
\
`   // Give CS to control`\
`     ((IDefineCoordSystem)_DefineCoordSysDialog).CoordSystem = coordSystem;`\
`   // Invoke control`\
`      Int32 result = ((IDefineCoordSystem)_DefineCoordSysDialog).Show();`\
`   // Integer return values are defined in CCSDefCoordSystemReturnConstants`\
`   // Following handling of _OutputCoordsystem will likely be dependent upon`\
`   // return value (won’t be needed on cancel, for example)`\
`   // If interop CoordSystem being edited was not previously defined`\
`      if (_OutputCoordsystem == null)`\
`         _OutputCoordsystem = new CoordSystem();`\
`   // This copies content from control’s Public API object to`\
`   // the interop object our form/command is using`\
`        coordSystem.InteropCoordSystem.CopyTo(_OutputCoordsystem);`\

## C++ COM Considerations

The applications that use #import to build code referencing coordinate
system typelibs will need to change that reference to new typelibs. The
following list contains the new typelib mappings.

- **PCSS.tlb** replace with **CCSCSServices.tlb**\
- **DefCoordSystem.tlb** replace with **CCSDefCS.tlb**\
- **UserSuppliedTransformation.tlb** replace with
  **CCSUserSuppliedTransformation.tlb**\
- **DCSOCX1.ocx** replace with **CCSDefCS.ocx**\

In the places where the C++ code referenced program identifiers known as
PROGIDs, the following items need to be replaced with new references:

- **UnitAndFormatSpec** replace with
  **Intergraph.CCS.UnitAndFormatSpec**\
- **GMRefSpaceMgr** replace with **Intergraph.CCS.RefSpaceMgr**\
- **CoordSystem** replace with **Intergraph.CCS.CoordSystem**\
- **DatumTransformation** replace with
  **Intergraph.CCS.DatumTransformation**\
- **GMTransMgr** replace with **Intergraph.CCS.TransMgr**\
- **GMAltCoordSystemPath** replace with
  **Intergraph.CCS.AltCoordSystemPath**\
- **CoordSystemsMgr** replace with **Intergraph.CCS.CoordSystemsMgr**\
- **UnitsOfMeasure** replace with **Intergraph.CCS.UnitsOfMeasure**\
- **GeoMedia.LeastSquares** replace with
  **Intergraph.CCS.LeastSquares**\
