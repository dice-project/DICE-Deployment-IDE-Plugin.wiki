The plug-in comes pre-installed with the [DICE IDE].

Once the plug-in is installed, navigate to your DICE Depoyment Service web page,
or use the command line tool to create a deployment container for deploying
your application. Please refer to the [Container management] section of the
DICE Deployment Service administration guide for instructions.

Next, configure the plug-in to use the container that you have just created.

1. In DICE IDE (Eclipse), open the **Window** menu and select **Preferences**.
2. On the left side of the Preferences dialog, click **Deployment Tools*.
3. In the main part of the dialog, enter the appropriate values:
  * Protocol: choose `http` or `https` to indicate which protocol the DICE
    deployment service uses for both the Web GUI and the API.
  * Server: enter the IP or the host name where the DICE Deployment Service is
    accessible.
  * Port: provide the port number of the DICE Deployment Service's Web GUI and
    the API service.
  * Container: enter the UUID of the container created for deploying your
    application into.
4. Click **OK** to confirm and save the preferences.

![DICE deployment service preferences](https://github.com/dice-project/DICE-Deployment-IDE-Plugin/raw/master/docs/images/Preferences.png)

[DICE IDE]: https://github.com/dice-project/DICE-Platform
[Container management]: https://github.com/dice-project/DICE-Deployment-Service/wiki/Installation#container-management