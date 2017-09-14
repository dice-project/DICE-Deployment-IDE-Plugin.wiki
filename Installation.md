# Installing the plug-in

## DICE Platform (DICE IDE)

The plug-in is already included with the [DICE IDE] installation, so no further action
is needed. Any updates will occur from the following update site:

`https://dice-project.github.io/DICE-Deployment-IDE-Plugin/updates`

## Eclipse

The plug-in requires Eclipse Neon 2 (version 4.6.2) or newer. On an IDE that
does not have the plug-in installed yet, add the following update site for
DICE Deployment Service Eclipse plug-in:

`https://dice-project.github.io/DICE-Deployment-IDE-Plugin/updates_standalone`

The plug-in is also available as a download from the GitHub's [release page].
In this case, please add a local site for DICE Deployment Service Eclipse
plug-in, pointing to the location where you unpacked the contents of the
release.

* Next, in the Install dialog, select the DICE Deployment Service repository in
  the **Work with** field. You should get a DICE Deployment service tree in the
  main panel.
* Click on the triangle to open the plugins and features: DICE Deployment
  Service Client, DICE Deployment Service Datastore, etc.
* Select all the plugins and services.
* Install the plug-ins.

# Configuring the plug-in

The DICE Deployment Service IDE plug-in is a client to one or more instances of
the DICE Deployment Service running in the testbed(s). Configuring the plug-in
means providing information on each of these instances centrally within the
Eclipse workspace.

1. In DICE IDE (Eclipse), open the **Window** menu and select **Preferences**.
2. Look up the **Deployment Tools** options panel. On the left side of the
   Preferences dialog, expand the **DICE** category and click **Deployment
   Tools**.

    ![DICE deployment service preferences](https://github.com/dice-project/DICE-Deployment-IDE-Plugin/raw/master/docs/images/Preferences.png)

3. To add a new DICE Deployment Service instance, click **Add**. Or, to edit
   an existing entry, select it on the list and click **Edit**.
4. In the dialog that opens, enter the appropriate values:

    * *Name*: provide a friendly name for the service to easily identify it from
      a list.
    * *Keystore file*: if the DICE Deployment Service uses HTTPS, then provide a
      file formatted as a Java compatible certificate store (e.g., `.jks`)
      containing the web certificate of the service service. Otherwise leave
      the field blank. See instructions on 
      [downloading][download-cert] the certificate and [importing][import-cert]
      it into the kestore.
    * *Keystore password*: if the DICE Deployment Service uses HTTPS and the
      keystore is protected with a password, provide the password here. Otherwise
      leave the field blank.
    * *Username*: provide your username for the DICE Deployment Service.
    * *Address*: provide an URL the instance of the DICE Deployment Deployment Service that you are adding. For example: `https://10.10.50.12`
    * *Password*: provide your password for the DICE Deployment Service.
    * *Default container*: if all of the above fields have correct values, this
      drop-down menu will be automatically populated with the list of the
      available virtual deployment containers at the service. Select the one

5. Click **OK** to confirm and save the preferences.
6. Click **OK** again to close the preferences.

The plug-in uses a secure store to save the sensitive parts of the
configurations. Implementation of this store depends on the underlying OS, but
at the first use you will likely be prompted to provide a master password for
the workspace and an optional password hint. We advise that you use a password
strength proportional to the level of sensitivity of the access to your
services. Use a good password manager such as [LastPass](https://www.lastpass.com/)
or [KeePass](http://keepass.info/).

Please note that to create the virtual deployment containers for deploying
your application, you need to navigate to your DICE Deployment Service web page,
or use the command line tool. Please refer to the [Container management] section
of the DICE Deployment Service administration guide for instructions.


[DICE IDE]: https://github.com/dice-project/DICE-Platform
[Container management]: https://github.com/dice-project/DICE-Deployment-Service/wiki/Installation#container-management
[release page]: https://github.com/dice-project/DICE-Deployment-IDE-Plugin/releases
[download-cert]: https://github.com/dice-project/DICE-Deployment-Service/blob/master/doc/certificates.md#downloading-server-certificate
[import-cert]: https://github.com/dice-project/DICE-Deployment-Service/blob/master/doc/certificates.md#importing-certificate-into-key-store