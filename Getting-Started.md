In the initial version, the DICE Deployment Service plug-in in Eclipse opens
a Web user application view of the application's deployment container.

To start, click on the **Deployment Service** menu and select the **DICE
Deployments Tool UI** option. This will open a new window of the built-in
browser, pointing to the view of the container. The address visited depends on
the [preferences provided](Installation.md).

![Deployment Service IDE menu](https://github.com/dice-project/DICE-Deployment-IDE-Plugin/raw/master/docs/images/UIMenu.png)

The user interface will first challenge the user for the proper credentials.

![Log into DICE deployment service web GUI](https://github.com/dice-project/DICE-Deployment-IDE-Plugin/raw/master/docs/images/Login.png)

Once you log in, you can upload a TOSCA blueprint of an application to
be deployed. Simple blueprints are available in the [example] folder of the
DICE Deployment Service repository. Examples of Big Data application blueprints
are also [available][DIA-examples].

1. Click on the **Upload Blueprint** button in the deployment container view.

![Empty container](https://github.com/dice-project/DICE-Deployment-IDE-Plugin/raw/master/docs/images/Container.png)

2. Select a `.yaml` file containing the blueprint of the application.
3. Confirm the upload by clicking the **Upload** button.

![Confirm uploaded blueprint](https://github.com/dice-project/DICE-Deployment-IDE-Plugin/raw/master/docs/images/UploadConfirm.png)

The deployment process will then proceed unattended. The container view shows
the progress of the deployment.

![Deployment in progress](https://github.com/dice-project/DICE-Deployment-IDE-Plugin/raw/master/docs/images/UploadProgress.png)

When the deployment is finished, a table showing output parameters of the
application will appear. Normally, this shows relevant information on the
deployed application, such as access point addresses.

![Deployment outputs](https://github.com/dice-project/DICE-Deployment-IDE-Plugin/raw/master/docs/images/DeploymentInputs.png)

To undeploy this application and replace it with a new one, the user needs to
upload a new blueprint, repeating the steps listed above.

The **Undeploy** button tears down the application and frees the resources.

[example]: https://github.com/dice-project/DICE-Deployment-Service/tree/master/example
[DIA-examples]: https://github.com/dice-project/DICE-Deployment-Examples