# Overview
All the files that can be customised to produce a particular "flavour" of the app are contained within a sub-directory within the "Customisations" root directory. It is possible to support multiple flavours within the same repository by added multiple sub-directories in the "Customisations" directory and creating Solution Configurations within Visual Studio to link to the appropriate files. [This video](https://youtu.be/ETD5xJMYm_Y) illustrates the process for adding a new flavour to the app.

**If you do not have a need for creating multiple flavours, you may simply edit the "Example" flavour that already exists which does not require adding Solution Configurations but simply involves editing the customisable files already in present for this flavour.**

## Limitations
The HTML files contained within the flavour directories are re-interpreted by the code rather than being displayed within a web page within the app. Consequently, this interpreter only understands a limited set of HTML tags. When editing these documents, developers must ensure they only use the supported HTML tags (listed in the unedited version of the documents for reference).

# Files and Purpose
**about.html** -- contains HTML-formatted text describing the app and the project. Can be edited to suit.

**accessibility.html** -- an HTML-formatted accessibility statement, part of compliance with Accessibility Legislation. Can be edited to suit.

**AndroidManifest.xml** -- Android meta-data file in which you will want to change the package name to the name you wish to associate with your app on Google Play. You can also specify version numbers (`versionName`) and build numbers (`versionCode`) here:

```xml
android:versionCode="218"
android:versionName="2.0.0"
package="uk.ac.manchester.linguasnappdist"
```

**AppResources.xaml** -- contains a dictionary of all the text resources used by the app. You may wish to change all the mentions of "LinguaSnapp" to something appropriate for your flavour. You may also wish to change the hex codes of the `Primary`, `Secondary` and `PrimaryLightBackground` colours to match your colour scheme.

**AppResources.xaml.cs** -- belongs with the above file but does not need editing.

**colors.xml** -- specifies colours specific to Android e.g. the status bar and dialog accents. Change hex codes as appropriate.

**dataprotection.html** -- an HTML-formatted privacy notice. Can be edited to suit.

**descriptorValues.txt** -- tab-separated list of descriptor values that are used to populate the pickers within the app. These must match what is used on the web application to avoid loss of information. Not recommended to edit but can be if necessary.

**endpoints.txt** -- tab-separated list of API endpoints and the web service URL. Can be edited to suit.

**Info.plist** -- iOS met-data file in which you will want to change the bundle ID (`CFBundleIdentifier`), version (`CFBundleShortVersionString`) and build numbers (`CFBundleVersion`)

```xml
<key>CFBundleIdentifier</key>
<string>uk.ac.manchester.linguasnappdist</string>
<key>CFBundleVersion</key>
<string>2.0.0.218</string>
<key>CFBundleShortVersionString</key>
<string>2.0.0</string>
```

**LaunchScreen.storyboard** -- iOS launch screen layout. The only thing you will need to change here is the background colour so that it matches the colour theme of the app. The values to change are the `backgroundColor` and `tintColor` tags, specifically the red, green and blue (RGB) components. Unfortunately, this file requires them to be specified as percentages. If you have a hex code, type it into Google to find various tools that can give you this information.

**strings.xml** -- Android-specific string resources including the `app_name` which will appear under the icon on the Android app drawer.

**tooltips.txt** -- tab-separated list of tooltip text used on the analysis page of the submission editor. Edit to suit but will need to correspond to your descriptors to make sense to the user.

## Icons
The app icon is used in various places throughout the app. Along with the stylised app name which appears as a page header throughout the app, these represent the customisable images within the app.

### Prerequisites
You will need to download and install Inkscape v1.x to open up the vector image templates (SVG) provided. Tutorials on how to use Inkscape can be found online but it is assumed here that you know how to change the colours of the images and add/remove text as required. **You will need to be running Windows to use the generation scripts (*.bat) provided.**

### Editing the Templates
There are three templates to edit in the Icons directory:

**icon_20px.svg** -- the icon used for iOS and legacy Android launchers and splash screens.

**adaptive_108px.svg** -- the icon used for modern Android launchers.

**ic_header_white.svg** -- the header logo used at the top of some of the pages.

Open these files in Inkscape and make whatever changes to the colours and or text you require then save the file. **Do not change the filenames otherwise Visual Studio won't be able to find them when they are generated.**

### Generating the Images
There are two batch scripts to be run sequentially which will generate the required PNG images from the SVG templates. Simply double click them to run. **These scripts assume that Inkscape has been installed to the default location. If you have installed Inkscape somewhere else then you will have to edit the path specified in the scripts**. You can check that everything has generated properly by looking into the "Icons/Android" and "Icons/iOS" directories to see if the example images have been overwritten with new ones.