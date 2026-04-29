## Executing the Command Wizard {#t158713 .heading2}

As a tool that helps you easily develop commands for GeoMedia-based
applications, the GeoMedia Command Wizard performs most of the work in
setting up a Visual C# or Visual Basic .NET project in which all
command-server functions are implemented. Specifically, GeoMedia-based
commands developed with the Command Wizard are automation servers.
GeoMedia exposes its objects to support programming functionality. Each
command exposes an automation interface to support its side of
communication in the GeoMedia-based application.

As part of this process, the Command Wizard generates a class module
and, depending on your input, a form. The Command Wizard creates the
parts of code that are typically the same for any commands that are
created for an application.

The following discussion explains how to use the Command Wizard and
shows how to create or edit a simple command. When the command is
created, you can create a Dynamic Link Library (DLL) and run the command
in GeoMedia. You can also choose a custom bitmap for your command that
you can add to the ribbon bar in GeoMedia.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Since GeoMedia 2020 has been
recompiled using Visual Studio 2017 and uses .NET 4.7.2, it is
recommended that existing C++/C# application commands be rebuilt with
Visual Studio 2017. It is recommended Visual Basic 6 commands also be
rebuilt.

The Command Wizard is a Visual Studio Extension called \"GeoMedia
Command Wizard\". It is automatically installed by the GeoMedia setup
procedure if it detects that Visual Studio is installed on the computer.
If you install Visual Studio after GeoMedia, you can add the GeoMedia
Command Wizard extension by double-clicking the gmcw.vsix file delivered
in the \"C:\\Program Files (x86)\\Hexagon\\GeoMedia
Professional\\Wizard\" folder. Perform the following steps to invoke the
Command Wizard:

1.  Open Visual Studio 2017 or 2019 by right-clicking the product icon
    and choosing \"Run as administrator\".
2.  Navigate to the Tools menu item and find the \"GeoMedia Command
    Wizard\" entry, click on it to launch.
