Welcome to the CropIndex-development wiki!

This page will contain the documentation for [MTRI](http://mtri.org/)/[IRI](http://iri.columbia.edu/)'s field collection app.

#1. Installing Packages#

The project is currently stored on Github and uses the Android Studio 1.1.0 IDE. This section will cover their installation.

###1.1 Installing Android Studio###

To install Android Studio, follow the instructions here: [https://developer.android.com/sdk/index.html](https://developer.android.com/sdk/index.html). 

The installation wizard should prompt you to install some version of Java Development Kit (JDK) and will get the basics of AS up and running. To see what JDK, if any, you have on a MacOS or Unix based machine, type `javac -version` in a terminal. In Windows it is listed in the Control Panel under a Java tab.

###1.2 Install Android SDK###

Once Android Studio is installed, open the SDK manager (![sdkmanagericon.png](https://github.com/staden/FarmLog-development/blob/master/wiki/sdkmanagericon.PNG)) and allow packages to install/update. Depending on the selection and your internet connection, this can take a very long time (hours). 

If you plan to use AVD (Android Studio's virtual device manager) to emulate Android devices for testing the app, make sure the box next to "Intel x86 Emulator Accelerator (HAXM installer)" in the "Extras" folder is checked.

###1.3 Emulation in Android Studio###

A big reason to use Android Studio is its integration of features from text editing to virtual deployment. If you plan to test the app on an Android device, you can skip this section.

Make sure the SDK manager installed the HAXM installer. If you encounter errors, make sure your CPU supports virtualization. This may require a trip into BIOS to enable this feature. It would be under something like "CPU options" or "Config". It may also be labeled "Vx-t" (not "Vx-d", this is something different).

Unless told not to or unable to, Android Studio should have set up a Nexus 5 Virtual Device upon installation. This and other virtual devices can be managed in the Android Virtual Device Manager (![avdmanagericon.png](https://github.com/staden/FarmLog-development/blob/master/wiki/avdmanagericon.PNG)). 

###1.4 Installing Github###

Git will need to be installed by following the steps here: 

>Mac: [https://mac.github.com/](https://mac.github.com/)  
>Windows: [https://windows.github.com/](https://windows.github.com/)  
>All/Other: [http://git-scm.com/downloads](http://git-scm.com/downloads)

Configure Git following these steps: [https://help.github.com/articles/set-up-git/](https://help.github.com/articles/set-up-git/)

#2. Source#

This section will describe how to access and edit source through with Git. 

###2.1 Getting project files source code with Git in Android Studio###

Android Studio can be configured to work with Git. Android Studio just needs to know where Git is in the filesystem. 

If you encounter version control errors in Android Studio, make sure in File>Settings>Version Control>Git, "Path to Git Executable:" is correct.

* On Windows a fresh install of GitHub for Windows 2.12 from [http://windows.github.com/](http://windows.github.com/) put my git.exe at `C:\Users\sam\AppData\Local\GitHub\PortableGit_*\bin\`. 

* On Macintosh enter the path to git.app.

* *Android Studio may still be able to clone the project files despite version control errors.*

Android Studio can clone and open the project from the Git repo from VCS>Checkout from Version Control>Git drop down menu.  

>VCS Repository URL: [https://github.com/staden/FarmLog-development.git](https://github.com/staden/FarmLog-development.git)  
>Parent Directory: /choose/a/place/for/project/  
>Directory Name: project_directory_name  

Let the Android Studio wizard clone the repo and open the project. If successful, you should see the following:

![firstimport.png](https://github.com/staden/FarmLog-development/blob/master/wiki/firstimport.PNG)

Press Alt+1 to view the project file tree.

###2.2 Getting project files without Android Studio###

If Android Studio is not cooperating with Git then AS can still be used as an editor as long as the project files are kept up to date manually. How you maintain your project file versions is your own decision, just try to use a system that is able to connect to the repo.

The easiest ways to connect to the repo are through an https request to <https://github.com/staden/FarmLog-development.git> from a browser or through one of the Git interfaces. 

Once you have cloned the project files from the repo, go to File>Open... and indicate where the local project directory is.

![openproject.png](https://github.com/staden/FarmLog-development/blob/master/wiki/openproject.PNG)

If successful, you should see the following:

![firstimport.png](https://github.com/staden/FarmLog-development/blob/master/wiki/firstimport.PNG)

Press Alt+1 to view the project file tree.

###2.3 Editing Source###

Once you can view the project source code, you can start to edit and deploy the app. Make sure you are in "Project View" as indicated in the drop-down menu near the top of the screenshot below:

![projectview.png](https://github.com/staden/FarmLog-development/blob/master/wiki/projectview.PNG)

The highlighted folder `main/` has all the important source code that we care about.

The `.java` files in `main/java/` control the logic of each portion of the app. The `.xml` files in `main/res/` provide the resources and layouts that are used by the java files.

When selecting one of the `fragment*_layout.xml` files, if the preview window throws this error:

![renderingerror.png](https://github.com/staden/FarmLog-development/blob/master/wiki/renderingerror.PNG)

Switch the Android Version (![androidversion.png](https://github.com/staden/FarmLog-development/blob/master/wiki/androidversion.PNG) to "API 21: Android 5.0.1". I don't know why this works, but it is nice to have a preview window. *Note: this preview window is only previewing the fragment, not necessarily exactly how the screen looks when the app is running.*  

#3. Building#

Source code can be tested on an Android device or a virtual device. How to conduct testing is up to you.

###3.0 Testing app "as-is"###

To test the app directly, copy `app/build/apk/app-debug.apk` onto an Android device. On the device, find `app-debug.apk` in a file browser and open it with something like a "package installer". Make sure "Unknown software sources" is enabled in the device settings.

###3.1 Building from source & deploying to an Android device###

Android Studio uses Gradle to package the project source code into an installable `.apk`. To do this go to Build>Make Project or press Ctrl+F9. Turning on the gradle console or event log by hovering over the square icon in the bottom left of the window should output the result of the build attempt. If successful, `app/build/outputs/apk/app-debug.apk` will be overwritten and can be copied to and installed on an Android device.

###3.2 Building from source & debugging with Android Studio###

Android Studio can display debug messages while connected to emulated or real Android devices. This can be more useful for development than installing an independent package.

To set up an emulator with Android Studio, follow the steps in [section 1.3](https://github.com/staden/FarmLog-development/wiki/FarmLog-development-Wiki#13-emulation-in-android-studio).

To test the project on an emulated or running device, press the green triangle (![runapp.png](https://github.com/staden/FarmLog-development/blob/master/wiki/runapp.PNG)). Android Studio will attempt to build the project and then adb (Android Debug Bridge) will start looking for devices. If successful, you should see this:

![avdrunningdevice.png](https://github.com/staden/FarmLog-development/blob/master/wiki/avdrunningdevice.png)

*If you don't see your device, or see something like "????????? NULL ????????", then adb cannot recognize Android on your device.*  
* On Unix machines restart adb as administrator with `adb kill-server && sudo adb start-server`. If the output shows that adb started successfully then go back to the green triangle (![runapp.png](https://github.com/staden/FarmLog-development/blob/master/wiki/runapp.PNG)) and see if your device appears in the AVD manager.  
* On Windows make sure you have the right drivers installed for your device from your device manufacturer's website.

Select whichever device you want to deploy to and the app should open on the device:

![runapp.png](https://github.com/staden/FarmLog-development/blob/master/wiki/runapp.png)

#4. Development#

Right now the "Navigation Drawer" activity layout is being used to control the workflow of the app:

![navdraw.png](https://github.com/staden/FarmLog-development/blob/master/wiki/navdraw.png)

Each tab in the navigation drawer menu corresponds to a layout `.xml` file in `main/res/` and a java class in `main/java/`. Data entry points will be drawn in the layout files and the data will be handled by the java code, though there is flexibility in how this is implemented.