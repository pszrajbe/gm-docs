#### Connecting to ERDAS APOLLO Catalog {#t425636 .heading4}

To search the records in an ERDAS APOLLO catalog you must first connect
to an ERDAS APOLLO server with the **ERDAS APOLLO Catalog Connection**
command. This command collects the parameters required by the **ERDAS
APOLLO Catalog Explorer** command to search an existing ERDAS APOLLO
catalog. Only one connection to an ERDAS APOLLO catalog can be open at a
time.

There are two workflows for connecting, as follows:

1.  Single-session -- The first time you start this command after
    installing GeoMedia, all the parameters on the
    **[ERDAS](erdas_apollo_catalog_connection_dialog_box.htm "ERDAS APOLLO Catalog Connection Dialog Box"){#h543070
    .jumptemplate target="_self"}**
    [](erdas_apollo_catalog_connection_dialog_box.htm "ERDAS APOLLO Catalog Connection Dialog Box"){#h543070_2
    .jumptemplate target="_self"} **[APOLLO Catalog
    Connection](erdas_apollo_catalog_connection_dialog_box.htm "ERDAS APOLLO Catalog Connection Dialog Box"){#h543070_3
    .jumptemplate target="_self"}** [dialog
    box](erdas_apollo_catalog_connection_dialog_box.htm "ERDAS APOLLO Catalog Connection Dialog Box"){#h543070_4
    .jumptemplate target="_self"} are blank. Once you fill them in, you
    can exit GeoMedia and restart it any number of times but while in
    the same session, all the parameters are retained, so you are not
    prompted again.
2.  Multi-session -- For a second (and subsequent sessions): For
    example, you log off your machine and go home for the day, or you
    restart GeoMedia (if you have logged off), or you provide your
    credentials to end a period of hibernation, and have left GeoMedia
    active. In both such instances, the connection information is
    preserved. For every new GeoMedia session, the password is
    automatically populated based on the username provided, if the
    username and password are the same as those used in the last
    session, and if they were saved by checking the **Save password**
    option.

To connect to the ERDAS APOLLO sever you must provide the Host URL on
which the ERDAS APOLLO server is hosted. You also provide an optional
the port number on which the ERDAS APOLLO server is running. Typically
this number is 80.

Authentication is optional. If you do not provide the authentication,
public services available on the host machine are used to get the
imagery.

- Authentication

  - Username to log on to the ERDAS APOLLO server.
  - Password. (You have the option of encrypting and saving the password
    for reuse.)

  ![light_bulb_icon](light_bulb_icon.png){#f769381
  .sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
  hspace="0" align="bottom" border="0"} Session preferences are
  automatically maintained for host name and port number, and for the
  username/password when you select the **Save Password** check box.

To connect to an ERDAS APOLLO catalog:

1.  Select **Manage Data \> Catalogs \> APOLLO Catalog** to open the
    **[ERDAS APOLLO Catalog
    Connection](erdas_apollo_catalog_connection_dialog_box.htm "ERDAS APOLLO Catalog Connection Dialog Box"){#h433670
    .jumptemplate target="_self"}** dialog box.

    ![EA Catalog Connection](o453358.png){#f453358
    .hgdalloutputslinkedgeomediatemplate height="266" width="351"
    vspace="0" hspace="0" align="bottom" border="0"}

2.  Type the host name in the **Host URL** field.

3.  *Optional:* Type the port number on which the APOLLO server is
    running in the **Port** field.

4.  Type your **Username** and its corresponding **Password**.

5.  *Optional:* Check the **Save password** check box.

6.  Click **OK**.

    A connection string is created out of the dialog box user inputs.
    Upon successful validation, the connection string is stored in the
    document object as an extended property available for retrieval by
    **ERDAS APOLLO Catalog Explorer**.

    An HTTP request is sent to fetch the version of the ERDAS APOLLO
    server. The version information received from the server is stored
    as an extended property for later use by **ERDAS APOLLO Catalog
    Explorer**.

``` preformatted-small
```
