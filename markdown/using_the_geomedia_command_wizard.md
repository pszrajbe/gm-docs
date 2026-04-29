# Overview of GeoMedia Command Wizard {#t158712 .heading1}

The GeoMedia Command Wizard is a tool that helps you easily develop
commands for GeoMedia-based applications. This section explains how to
extend a GeoMedia-based application by creating or editing a Microsoft
Visual C# or Microsoft Visual Basic .NET project that is developed as a
command for a GeoMedia-based application.

You must run gmcw.vsix to register the Command Wizard and its
components. You must also have Administrator privileges on the system on
which you are running the Command Wizard or InstallAppCmd.exe, in order
for your commands to be properly registered. Because of the needed
administrative privileges, you must launch Visual Studio or the Command
Prompt with the \"Run as administrator\" option. By default, the Command
Wizard registers the command using the command name as the /cmdset name.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Since GeoMedia 2020 has been
recompiled using Visual Studio 2017 and uses .NET 4.7.2, it is
recommended that existing C++/C# application commands be rebuilt with
Visual Studio 2017. It is recommended Visual Basic 6 commands also be
rebuilt.

*InstallAppCmd* utility (inputs dll and xml file path) registers the
command under the Local Machine key:

``` preformatted
HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Intergraph\GeoMedia Professional\<product version>\ApplicationCommands\...
```
