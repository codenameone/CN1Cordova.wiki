The cn1-cordova-tools project includes a set of ANT targets to generate Codename One Cordova App, and Plugin Netbeans projects.

See [Installation Instructions](https://github.com/codenameone/CN1Cordova#installing-the-tools) before reading this doc.

## Listing Available Targets

~~~~
$ ant -p
~~~~

e.g.

~~~~
Steves-iMac:cn1-cordova-tools shannah$ ant -p
Buildfile: /Users/shannah/cn1_files/CN1Cordova/tests/test_builds/dist/cn1-cordova-tools/build.xml
Tools for creating Codename One Cordova Projects
Main targets:

 create         Create a new Codename One cordova project
 create-plugin  Create a new Codename One cordova library project
 help           CLI Usage instructions
Default target: help
~~~~

## Creating a New Project

~~~~
ant create -Did=<id> -Dname=<name> [-Ddest=<dest>]
~~~~

### Properties

| Name | Description | Required | E.g. | Default |
|---|---|---|---|---|
| `id` | The package name for the app.  | Yes | com.codename1.hello | None |
| `name` | The name for the app.  This will also be used for the name of the project's directory.  Spaces and special characters will be stripped out for the directory name. | Yes | Hello World | None |
| `dest` | The destination directory where the project should be created.  This should point to the parent directory of the resulting project, and not the project directory itself. | No | /Users/shannah/myprojects | The cn1-cordova-tools directory |

### Example Usage

Creating a new Cordova Project with package name "com.codename1.hello" and app name "Hello Cordova"

~~~~
$ ant create -Did=com.codename1.hello -Dname="Hello Cordova"
Buildfile: /path/to/cn1-cordova-tools/build.xml

create:
[createCordovaApp] Output directory is /path/to/cn1-cordova-tools
     [copy] Copying 90 files to /path/to/cn1-cordova-tools/HelloCordova
     [copy] Copied 63 empty directories to 17 empty directories under /path/to/cn1-cordova-tools/HelloCordova
[createCordovaApp] Updating Netbeans properties file /path/to/cn1-cordova-tools/HelloCordova/nbproject/project.properties
[createCordovaApp] Your Codename One Cordova Project has been created at /path/to/cn1-cordova-tools/HelloCordova.  
[createCordovaApp] You can now open this project in NetBeans

BUILD SUCCESSFUL
Total time: 0 seconds
~~~~

## Converting Existing Cordova App to a Netbeans project

~~~~
ant create -Dsource=<source> [-Ddest=<dest>]
~~~~

### Properties

| Name | Description | Required | E.g. | Default |
|---|---|---|---|---|
| `source` | The path to the cordova app project to import.  | Yes | /path/to/my/app | None |
| `dest` | The destination directory where the project should be created.  This should point to the parent directory of the resulting project, and not the project directory itself. | No | /Users/shannah/myprojects | The cn1-cordova-tools directory |

NOTE:  This target will also generate library projects for each plugin of the app inside the resulting project's "plugins" directory.  Each of these projects is a Netbeans Codename One Library project, with a "cordova-tools" directory of its own, and a set of targets for updating the parent project.  Native code is not imported automatically.  You'll need to implement native plugins in Java.

### Example Usage

Creating a new Netbeans project, importing the existing Cordova app at `../../sample-inputs/WeatherApp`.  This will set the package name and app name to match the settings in the WeatherApp's config XML file.

~~~~
$ ant create -Dsource=../../sample-inputs/WeatherApp
Buildfile: /path/to/cn1-cordova-tools/build.xml

create:
[createCordovaApp] Output directory is /path/to/cn1-cordova-tools
     [copy] Copying 90 files to /path/to/cn1-cordova-tools/WeatherApp
     [copy] Copied 63 empty directories to 17 empty directories under /path/to/cn1-cordova-tools/WeatherApp
Trying to override old definition of task help

import:
[importCordovaApp] The plugin cordova-plugin-whitelist was not automatically imported.  Please install the equivalent plugin as a .cn1lib
     [copy] Copying 9 files to /path/to/cn1-cordova-tools/WeatherApp/src/html
[createCordovaApp] Couldn't convert version, Codename One versions must be decimal numbers for increased portability
[importCordovaApp] Updating Netbeans properties file /path/to/dist/cn1-cordova-tools/WeatherApp/nbproject/project.properties
[importCordovaApp] Successfully imported cordova project at ../../sample-inputs/WeatherApp

refresh-plugins:
[generateCordovaPlugins] /path/to/cn1-cordova-tools/WeatherApp/src/html/cordova_plugins.js was generated successfully.
[createCordovaApp] Your Codename One Cordova Project has been created at /path/to/cn1-cordova-tools/WeatherApp.  
[createCordovaApp] You can now open this project in NetBeans

BUILD SUCCESSFUL
Total time: 1 second
~~~~

## Creating a New Library Project

~~~~
ant create-plugin -Did=<id> [-Dsource=<source>] [-Ddest=<dest>]
~~~~

### Properties

| Name | Description | Required | E.g. | Default |
|---|---|---|---|---|
| `id` | The Cordova plugin ID.  If no `source` is provided, then this will attempt to import the plugin from the Cordova plugin repository using the cordova CLI/npm. | Yes | `cordova-plugin-media` | None |
| `source` | Optional path to the plugin's directory (e.g. /cordova-app/plugins/cordova-plugin-media) or a URL to a git repository with the plugin | No | `/path/to/cordova-app/plugins/cordova-plugin-media` or `https://github.com/someone/aplugin.git#r0.0.1:/my/sub/dir` | None |
| `dest` | The destination directory where the project should be created.  This should point to the parent directory of the resulting project, and not the project directory itself. | No | /Users/shannah/myprojects | The cn1-cordova-tools directory |

NOTE:  If you create a library project as a child directory of a Codename One Cordova App project, then the library can be easily kept in sync using its "install" target in its "cordova-tools" directory.