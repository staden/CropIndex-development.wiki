Welcome to the CropIndex-development wiki!

This page will contain the documentation for [MTRI](http://mtri.org/)/[IRI](http://iri.columbia.edu/)'s field collection app.

#1. Installing Packages#

The project is currently stored on Github and uses the Android Studio 1.2.0 IDE. This section will cover their installation.

###1.1 Installing Android Studio###

To install Android Studio, follow the instructions here: [https://developer.android.com/sdk/index.html](https://developer.android.com/sdk/index.html). 

The installation wizard should prompt you to install some version of Java Development Kit (JDK) and will get the basics of AS up and running. To see what JDK, if any, you have on a MacOS or Unix based machine, type `javac -version` in a terminal. In Windows it is listed in the Control Panel under a Java tab.

###1.2 Install Android SDK###

Once Android Studio is installed, open the SDK manager (![sdkmanagericon.png](https://github.com/staden/CropIndex-development/blob/master/wiki/sdkmanagericon.PNG)) and allow packages to install/update. Depending on the selection and your internet connection, this can take a very long time (hours). 

If you plan to use AVD (Android Studio's virtual device manager) to emulate Android devices for testing the app, make sure the box next to "Intel x86 Emulator Accelerator (HAXM installer)" in the "Extras" folder is checked.

###1.3 Emulation in Android Studio###

A big reason to use Android Studio is its integration of features from text editing to virtual deployment. If you plan to test the app on an Android device, you can skip this section.

Make sure the SDK manager installed the HAXM installer. If you encounter errors, make sure your CPU supports virtualization. This may require a trip into BIOS to enable this feature. It would be under something like "CPU options" or "Config". It may also be labeled "Vx-t" (not "Vx-d", this is something different).

Unless told not to or unable to, Android Studio should have set up a Nexus 5 Virtual Device upon installation. This and other virtual devices can be managed in the Android Virtual Device Manager (![avdmanagericon.png](https://github.com/staden/CropIndex-development/blob/master/wiki/avdmanagericon.PNG)). 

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

>VCS Repository URL: [https://github.com/staden/CropIndex-development.git](https://github.com/staden/CropIndex-development.git)  
>Parent Directory: /choose/a/place/for/project/  
>Directory Name: project_directory_name  

Let the Android Studio wizard clone the repo and open the project. If successful, you should see the following:

![firstimport.png](https://github.com/staden/CropIndex-development/blob/master/wiki/firstimport.PNG)

Press Alt+1 to view the project file tree.

###2.2 Getting project files without Android Studio###

If Android Studio is not cooperating with Git then AS can still be used as an editor as long as the project files are kept up to date manually. How you maintain your project file versions is your own decision, just try to use a system that is able to connect to the repo.

The easiest ways to connect to the repo are through an https request to <https://github.com/staden/CropIndex-development.git> from a browser or through one of the Git interfaces. 

Once you have cloned the project files from the repo, go to File>Open... and indicate where the local project directory is.

![openproject.png](https://github.com/staden/CropIndex-development/blob/master/wiki/openproject.PNG)

If successful, you should see the following:

![firstimport.png](https://github.com/staden/CropIndex-development/blob/master/wiki/firstimport.PNG)

Press Alt+1 to view the project file tree.

###2.3 Editing Source###

Once you can view the project source code, you can start to edit and deploy the app. Make sure you are in "Project View" as indicated in the drop-down menu near the top of the screenshot below:

![projectview.png](https://github.com/staden/CropIndex-development/blob/master/wiki/projectview.PNG)

The highlighted folder `main/` has all the important source code that we care about.

The `.java` files in `main/java/` control the logic of each portion of the app. The `.xml` files in `main/res/` provide the resources and layouts that are used by the java files.

When selecting one of the `fragment*_layout.xml` files, if the preview window throws this error:

![renderingerror.png](https://github.com/staden/CropIndex-development/blob/master/wiki/renderingerror.PNG)

Switch the Android Version (![androidversion.png](https://github.com/staden/CropIndex-development/blob/master/wiki/androidversion.PNG) to "API 21: Android 5.0.1". I don't know why this works, but it is nice to have a preview window. *Note: this preview window is only previewing the fragment, not necessarily exactly how the screen looks when the app is running.*  

#3. Building#

Source code can be tested on an Android device or a virtual device. How to conduct testing is up to you.

###3.0 Testing app "as-is"###

To test the app directly, copy `app/build/apk/app-debug.apk` onto an Android device. On the device, find `app-debug.apk` in a file browser and open it with something like a "package installer". Make sure "Unknown software sources" is enabled in the device settings.

###3.1 Building from source & deploying to an Android device###

Android Studio uses Gradle to package the project source code into an installable `.apk`. To do this go to Build>Make Project or press Ctrl+F9. Turning on the gradle console or event log by hovering over the square icon in the bottom left of the window should output the result of the build attempt. If successful, `app/build/outputs/apk/app-debug.apk` will be overwritten and can be copied to and installed on an Android device.

###3.2 Building from source with Android Studio###

Android Studio can display debug messages while connected to emulated or real Android devices. This can be more useful for development than installing an independent package.

To set up an emulator with Android Studio, follow the steps in [section 1.3](https://github.com/staden/CropIndex-development/wiki#13-emulation-in-android-studio).

To test the project on an emulated or running device, press the green triangle (![runapp.png](https://github.com/staden/CropIndex-development/blob/master/wiki/runapp.PNG)). Android Studio will attempt to build the project and then adb (Android Debug Bridge) will start looking for devices. If successful, you should see this:

![avdrunningdevice.png](https://github.com/staden/CropIndex-development/blob/master/wiki/avdrunningdevice.png)

*If you don't see your device, or see something like "????????? NULL ????????", then adb cannot recognize Android on your device.*  
* On Unix machines restart adb as administrator with `adb kill-server && sudo adb start-server`. If the output shows that adb started successfully then go back to the green triangle (![runapp.png](https://github.com/staden/CropIndex-development/blob/master/wiki/runapp.PNG)) and see if your device appears in the AVD manager.  
* On Windows make sure you have the right drivers installed for your device from your device manufacturer's website.  

Select whichever device you want to deploy to and the app should open on the device:  

![runapp.png](https://github.com/staden/CropIndex-development/blob/master/wiki/runapp.png)  

The Android logcat window (Alt+6) is very useful to have open while the app is running, especially when the app crashes. Often it will show an error traceback that includes specific files and line numbers.  

#4. Development  

Right now the "Navigation Drawer" activity layout is being used to control the workflow of the app:  

![navdraw.png](https://github.com/staden/CropIndex-development/blob/master/wiki/navdraw.png)  

Each tab in the navigation drawer menu corresponds to a layout `.xml` file in `main/res/` and a java class in `main/java/`.  

##4.1 XML Layouts  

Inside `CropIndex-development/app/src/main/res` we have all of the resources that are used in the app. These include image files for icons and logos, and xml files containing other layout objects. All static values and objects are established as resources in this directory.  

The "views" that the user will interact with are contained in `res/layouts/`. They include:  
[fragment0_layout.xml](https://github.com/staden/CropIndex-development/wiki#411_fragment0_layout.xml)  
[fragment1_layout.xml](https://github.com/staden/CropIndex-development/wiki#412_fragment1_layout.xml)  
[fragment2_layout.xml](https://github.com/staden/CropIndex-development/wiki#413_fragment2_layout.xml)  
[fragment3_layout.xml](https://github.com/staden/CropIndex-development/wiki#414_fragment3_layout.xml)  
[fragment4_layout.xml](https://github.com/staden/CropIndex-development/wiki#415_fragment4_layout.xml)  
[fragment5_layout.xml](https://github.com/staden/CropIndex-development/wiki#416_fragment5_layout.xml)  
[fragment6_layout.xml](https://github.com/staden/CropIndex-development/wiki#417_fragment6_layout.xml)  
[fragment7_layout.xml](https://github.com/staden/CropIndex-development/wiki#418_fragment7_layout.xml)  

###4.1.1 `fragment0_layout.xml`  

This is what the user sees first. There are five objects in this layout (2 TextView, 2 ImageView, 1 Button), organized in a RelativeLayout such that each object's position is determined relative to one or more of the others'.  

![fragment0.png](https://github.com/staden/CropIndex-development/blob/master/wiki/fragment0.png)  

###4.1.2 `fragment1_layout.xml`  

This layout has 10 objects, though several are invisible until data is entered. A ScrollView container is used to hold all the objects beneath the title in case the screen is not big enough to display everything.  

![fragment1.png](https://github.com/staden/CropIndex-development/blob/master/wiki/fragment1.png)  

###4.1.3 `fragment2_layout.xml`  

Similar to fragment1.java, but simpler.  

![fragment2.png](https://github.com/staden/CropIndex-development/blob/master/wiki/fragment2.png)  

###4.1.4 `fragment3_layout.xml`  

Here a GridLayout is used to organize quality levels into a table.  

![fragment3.png](https://github.com/staden/CropIndex-development/blob/master/wiki/fragment3.png)  

###4.1.5 `fragment4_layout.xml`  

ScrollView again.  

![fragment4.png](https://github.com/staden/CropIndex-development/blob/master/wiki/fragment4.png)  

###4.1.6 `fragment5_layout.xml`  

Here there are two TextView objects that update when data is entered into the dialog alerts triggered by the button presses. The third button updates the ImageView and one of the TextView objects.

![fragment5.png](https://github.com/staden/CropIndex-development/blob/master/wiki/fragment5.png)  

###4.1.7 `fragment6_layout.xml`  

This fragment is currently empty (as of May 6), and is meant to hold guidelines for the form's criteria. Since it is only meant to display information and not receive data, all the necessary layout objects can be created here in `fragment6_layout.xml`.  

To add objects to and customize this section or other layouts, [http://developer.android.com/guide/topics/ui/declaring-layout.html](http://developer.android.com/guide/topics/ui/declaring-layout.html) is a good reference.

###4.1.8 `fragment7_layout.xml`  

This fragment previews all the data so it may be saved locally or transferred to the phone's email app. GridView and ScrollView are also used to facilitate viewing.  

![fragment7.png](https://github.com/staden/CropIndex-development/blob/master/wiki/fragment7.png)  

###4.1.9 Other Important Resources  

`res/values/strings.xml` contains all the string resources used in the app.

`res/AndroidManifest.xml` contains all the permissions used by the app, plus some app metadata.

##4.2 Java Classes  

Inside `CropIndex-development/app/src/main/java/org/mtri/navdraw/` we have the following classes:  
[fragment0.java](https://github.com/staden/CropIndex-development/wiki#421-fragment0.java)  
[fragment1.java](https://github.com/staden/CropIndex-development/wiki#422-fragment1.java)  
[fragment2.java](https://github.com/staden/CropIndex-development/wiki#423-fragment2.java)  
[fragment3.java](https://github.com/staden/CropIndex-development/wiki#424-fragment3.java)  
[fragment4.java](https://github.com/staden/CropIndex-development/wiki#425-fragment4.java)  
[fragment5.java](https://github.com/staden/CropIndex-development/wiki#426-fragment5.java)  
[fragment6.java](https://github.com/staden/CropIndex-development/wiki#427-fragment6.java)  
[fragment7.java](https://github.com/staden/CropIndex-development/wiki#428-fragment7.java)  
[GPSTracker.java](https://github.com/staden/CropIndex-development/wiki#429-GPSTracker.java)  
[MainActivity.java](https://github.com/staden/CropIndex-development/wiki#4210-MainActivity.java)  
[NavigationDrawerFragment.java](https://github.com/staden/CropIndex-development/wiki#4211-NavigationDrawerFragment.java)  

###4.2.1 `fragment0.java`  

This is what the user sees first. The only functionality integrated here is a RESET FORM button to restore the initial state of the form and clear any data previously entered.  

###4.2.2 `fragment1.java`  

Records owner, day, month, year, latitude, longitude  

###4.2.3 `fragment2.java`  

Records rainfall, temperature  

###4.2.4 `fragment3.java`  

Records crop type, % excellent, % good, % fair, % poor, % very poor

###4.2.5 `fragment4.java`  

Records soil organic content level, soil moisture levels (surplus, adequate, short, very short)

###4.2.6 `fragment5.java`  

Records notes and images/filenames

###4.2.7 `fragment6.java`  

This fragment is currently empty, and is meant to hold guidelines for the form's criteria. Since it is not meant to display information and not receive data, all the necessary layout objects can be created in `fragment6_layout.xml`.  

###4.2.8 `fragment7.java`  

Formats data into CSV for local storage or emailing.

###4.2.9 `GPSTracker.java`  

Fetches lat/lng from gps. Based on tutorial from http://www.javaexperience.com/  

###4.2.10 `MainActivity.java`  

This class holds the "global" variables that the app is designed to collect, and handles navigation between fragments.

###4.2.11 `NavigationDrawerFragment.java`  

Implements the Navigation Drawer functionality.  

##4.3 Basic Data Workflow

The data this app is designed to collect is as follows:  

`owner (FarmID), year, month, day, latitude, longitude, temperature, rainfall, primarycrop (crop1), c1_excellent, c1_good, c1_fair, c1_poor, c1_vpoor, humus (soil organic content), sm_surplus, sm_adequate, sm_short, sm_vshort, images, notes`

Each value is stored as a primitive data type (String, Integer, or double) in `MainActivity.java` and updated by users interacting with `fragment*.java`. The specific Java file that updates each variable are listed in [Section 4.2](https://github.com/staden/CropIndex-development/wiki#42-Java-Classes).  

#5. Usage  

###5.1 Data Entry

The app is initialized and ready to receive data upon installation. To enter data, go through the navigation drawer and fill any fields. Once filled, submit a record by selecting SUBMIT at any time. Ensure the previewed data is all correct and choose a submission method.  

To start a new form, choose RESET FORM in fragment 0 (titled 'Overview').  

###5.1 Outputs

Outputs are formatted as CSVs with the above list as the header and each new farm record on a new line with all the values separated by commas.  

There are currently 2 ways of storing data (in fragment 7): SD CARD and EMAIL. These methods correspond to the 2 output files are created in external storage: `local_forms.csv` and `single_record.csv`.  

The SD CARD option will append a line that contains all the entered values to `local_forms.csv`. The purpose of this is to be able to save local records when no network is available to upload data. When data is available, this file can be attached to an email and all locally stored records will be uploaded.  

The EMAIL option will create `single_record.csv` that contains only the data entered during the active session (no previously saved data). This file and any image that were taken during the session are sent as attachments to the email app.  

#6. References

The best general resource for everything is: [http://developer.android.com/guide/index.html](http://developer.android.com/guide/index.html). Most concepts can be found in the folding menu. This is the best place to start.

For specific issues (ie How do I pass variables between fragments?), a well-constructed Google search should find several others asking the same question in forums like Stack Overflow. Current forum contributions (2013-5) are typically more useful since the Android platform is pretty dynamic, but this is not always the case.

