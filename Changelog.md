## 0.3.0 - Intermediate version

* Upgrade to a fully integrated Eclipse plug-in. This removes the web views
  into virtual deployment containers.
* New preferences page for adding and managing access points to DICE Deployment
  Services.
* The preferences dynamically poll the RESTful interface from DICE Deployment
  Service to provide up-to-date virtual deployment container list.
* New panel showing live status of the virtual deployment containers.
* Eclipse plug-ins are now built using Tycho maven plug-in.
* Automatic bundling of the deployment resources with the deployment blueprint.
* Client has a TLS support.
* Options and menu actions are now consolidated with the DICE platform's common
  options and menu entries.

## 0.1.2 - Initial working version

* Preferences page for setting the DICE deployment service's
  access point and the container UUID for the application
  to be deployed.
* Integrated the DICE deployment service using Eclipse's
  built-in web browser.
