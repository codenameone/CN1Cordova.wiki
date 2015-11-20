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

### Example Usage

~~~~
$ ant add-plugin -Did=cordova-plugin-media
Buildfile: /path/to/myapp/cordova-tools/build.xml

add-plugin:
[generateCordovaLibraryProject] , ant.project.default-target=help, java.vm.specification.name=Java Virtual Machine Specification, sun.io.unicode.encoding=UnicodeBig, user.name=shannah, java.vm.specification.vendor=Oracle Corporation, java.home=/Library/Java/JavaVirtualMachines/jdk1.8.0_11.jdk/Contents/Home/jre, ant.file=/path/to/myapp/cordova-tools/build.xml, dest=/path/to/myapp/plugins, user.home=/Users/shannah, os.arch=x86_64}
     [exec] Creating a new cordova project.
     [exec] Fetching plugin "cordova-plugin-media" via npm
     [copy] Copying 22 files to /path/to/myapp/plugins/cordova-plugin-media
     [copy] Copied 15 empty directories to 9 empty directories under /path/to/myapp/plugins/cordova-plugin-media
     [copy] Copying 3 files to /path/to/myapp/plugins/cordova-plugin-media/src/html/plugins/cordova-plugin-media/www
     [copy] Copying 1 file to /path/to/myapp/plugins/cordova-plugin-media/src
[generateCordovaLibraryProject] Codename One Cordova library project successfully created at /path/to/myapp/plugins/cordova-plugin-media
   [delete] Deleting directory /var/folders/k7/b5qdhxt88v58wp008k8yxy180000gn/T/cordova4960894754828736926temp

BUILD SUCCESSFUL
Total time: 2 seconds
~~~~



