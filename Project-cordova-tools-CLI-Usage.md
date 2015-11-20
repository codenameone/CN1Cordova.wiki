Every Codename One cordova project contains a subdirectory named "cordova-tools" which contains an ANT script for performing useful cordova-related management function such as adding plugins, and refreshing the project when plugins have been added to the project.

## Listing Targets

~~~~
$ ant -p
Buildfile: /Users/shannah/cn1_files/CN1Cordova/tests/test_builds/dist/cn1-cordova-tools/WeatherApp/cordova-tools/build.xml
Tools for cordova applications
Main targets:

 add-plugin       Adds a plugin to this project
 help             CLI Usage instructions
 import           Imports existing cordova app.  usage: ant import -Dsource=/path/to/app
 refresh-plugins  Regenerates the cordova_plugins.js file
Default target: help
~~~~

## Adding A Plugin By ID

~~~~
ant add-plugin -Did=<id>
~~~~

*Description*: Adds a Cordova plugin to the project from the Cordova Plugin Repository.

This will generate a Codename One Cordova Library project in this project's "plugins" directory.  The resulting library project, a NetBeans project, will include all of the cross-platform HTML, Javascript, and CSS files from the original plugin, but will not include any native implementations.  These implementations will have to be implemented in the project manually.  The project will also include its own "cordova-tools" directory with a set of ANT targets for building the plugin as a cn1lib, and updating the parent project automatically when changesare made.

### Properties

| Name | Description | Required | Example | Default |
| --- | --- | --- | --- | --- |
| `id` | The module ID.  This should match the ID of the module in the cordova plugin repository. | Yes | `cordova-plugin-media` | None |





