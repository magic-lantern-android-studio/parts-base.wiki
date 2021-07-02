This page provides information on developing the Magic Lantern Android Studio **parts.jar** library.

# Table of Contents

* [Dependencies](#dependencies)
* [Build Application Framework Base Library](#build-application-framework-base-library)
  * [Export Jars](#export-jars)
    * [Export Sources Jar](#export-sources-jar)
  * [Build min3d Aar](#build-min3d-aar)
  * [Stage Jars](#stage-jars)
* [Unit Testing](#unit-testing)

## Dependencies

The following Magic Lantern Android Studio libraries must first be built prior to building the parts.jar library.

* Android Magic Lantern Core Math Utility Library, **mlmath.jar** (see build instructions for [mlmath.jar](https://github.com/magic-lantern-android-studio/core-math/wiki/Developer-Home-Page))
* Android Magic Lantern Core Runtime Engine Library, **mlert.jar** (see build instructions for [mlert.jar](https://github.com/magic-lantern-android-studio/core-runtime/wiki/Developer-Home-Page))

## Build Application Framework Base Library

To build the Magic Lantern Base library, ***parts.jar***, open the existing Android Studio project found at **"~/MagicLantern/parts-base"**. In the Android Studio launch screen, select **"Open an Existing Project"**. In the **"Open File or Project"** dialog panel, navigate to *"~/MagicLantern/parts-base"* directory and select **"OK"**. This will bring up the main Android Studio IDE, showing the *"parts-base"* project in the **"Project"** window (you may need to expand this Window to see the project). By default, the project should successfully build.

> Note: You may need to install the build tools and sync the project before the build is successful. The **"Messages Gradle Sync"** window will display an Error if this is the case.

### Export Jars

Export the jar by running the **"exportJar"** Gradle task. To do this, open the **"Gradle"** window and navigate to the **"parts-base->app->Tasks->other"** folder. There you should see an *"exportJar"* task; run the task by selecting it (double-click). The *parts.jar* library will be created in the project's *"app/release"* directory.

#### Export Sources Jar

The source files may also be exported to a jar by running the **"exportSourcesJar"** Gradle task. To do this, open the **"Gradle"** window and navigate to the **"core-math->app->Tasks->other"** folder. There you should see an *"exportSourcesJar"* task; run the task by selecting it (double-click). The *parts-sources.jar* library will be created in the project's *"app/release"* directory.

### Build min3d Aar

The **min3d-debug.aar** module may need to be built. If so, then select the **"Make Module 'parts-base.min3d'"** sub-menu item found in the pull-down menu when **"Build"** is selected.

This should build the _parts-base/min3d/build/outputs/aar/min3d-debug.arr_ Android archive file.

### Stage Jars

Copy the *parts.jar* library to the other Magic Lantern projects that are dependent upon it. This can be done by running the ***"~/MagicLantern/mle-tools/scripts/stagelibs.py"*** python script. Pass in the name of the project, **parts-base**, to copy the jar library:

~~~
$ cd ~/MagicLantern
$ ~/MagicLantern/mle-tools/scripts/stagelibs.py parts-base
~~~

The output should look like:

~~~
Staging parts-base...
	Updating parts-actors
	Updating parts-mrefs
	Updating parts-props
	Updating parts-roles
	Updating parts-sets
	Updating parts-stages
	Updating titles-imagetest
	Updating titles-modeltest
	Updating titles-hellocube
	Updating titles-cubetest
	Updating test-min3d_01
	Updating test-min3d_02
...Done
~~~
