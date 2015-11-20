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

~~~~
Steves-iMac:cn1-cordova-tools shannah$ ant create -Did=com.codename1.hello -Dname="Hello Cordova"
Buildfile: /Users/shannah/cn1_files/CN1Cordova/tests/test_builds/dist/cn1-cordova-tools/build.xml

create:
[createCordovaApp] Output directory is /Users/shannah/cn1_files/CN1Cordova/tests/test_builds/dist/cn1-cordova-tools
     [copy] Copying 90 files to /Users/shannah/cn1_files/CN1Cordova/tests/test_builds/dist/cn1-cordova-tools/HelloCordova
     [copy] Copied 63 empty directories to 17 empty directories under /Users/shannah/cn1_files/CN1Cordova/tests/test_builds/dist/cn1-cordova-tools/HelloCordova
[createCordovaApp] Updating Netbeans properties file /Users/shannah/cn1_files/CN1Cordova/tests/test_builds/dist/cn1-cordova-tools/HelloCordova/nbproject/project.properties
[createCordovaApp] Your Codename One Cordova Project has been created at /Users/shannah/cn1_files/CN1Cordova/tests/test_builds/dist/cn1-cordova-tools/HelloCordova.  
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
