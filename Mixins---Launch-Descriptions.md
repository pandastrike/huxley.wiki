Launch descriptions are folders within the current application's `launch` directory that contain files describing how to deploy (launch) a given component.

Typically, a launch description will contain a Dockerfile and an init file, named `<component>.service` or (if more than a single instance of the component might be deployed) `<component>@.service`. 

In addition, it may contain a configuration file. The configuration file, named `config.yaml`, makes it easier to customize a launch description without needing to modify the Dockerfile or the init file. 