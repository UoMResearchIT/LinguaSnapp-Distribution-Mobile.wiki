<p align="center">
<img src="images/LS_Icons.png" width="256"/>
</p>

This is a guide to setting up and publishing the mobile application for LinguaSnapp. The mobile app runs on both iOS and Android using the same source code, it has been tested on the Samsung Core Prime and Apple iPhone 5 smartphones. It will be most effective with devices that have GPS and as many devices as possible should be tested prior to launch. This document should be read in conjunction with the other installation guides within the LinguaSnapp distribution pack. These guides are located within the documentation folder of the pack. This is Part 2 of the installation guide and should be completed before the web application and webservice, but after the database. Please make sure that you have unzipped the Distribution package before starting, and work from the extracted folder, not the zip file.

For more information about LinguaSnapp please see the document entitled An Overview of LinguaSnapp, plus visit the website http://www.linguasnapp.manchester.ac.uk.

Links in the document are correct when accessed in August 2016, but may change in the future.

# Requirements

## Overview
* For iOS release:
  * Apple Developer  and iTunes accounts
  * iOS Distribution certificate, ‘p12’ file and provisioning profile.
  * OpenSSL (if using Windows to build the app)
* For Android release:
  * Google Play (or other Android app store) account.
  * Android development certificate
* PhoneGap Build account
* Source code for the LinguaSnapp mobile app
* URL for the webservice and web application.
* Any required launch icons and graphics.
* Google Chrome for testing.

## Details
In order to develop or distribute the app for iOS an Apple Developer account is needed. (https://developer.apple.com/account/).  The host institution may already have its own account, in which case the LinguaSnapp developer’s account can be linked to the host institution without purchasing a license. Otherwise a license is required. An iOS app also requires a Distribution certificate, ‘p12’ file and provisioning profile which can be obtained online using the Apple Developer account and OpenSSL (the latter is needed if the development machine is a Windows machine). For publishing an iTunes Connect account is required, and again this might be done via the host institution, but otherwise should be free with the Apple Developer account. See section 1.3 for creating the files on Windows.

Android does not require a developer account in order to develop the app (i.e. during testing), however in order to release it to a store (such as Google Play) an appropriate account for that store will be needed (e.g. https://play.google.com/apps/publish/signup/ ). The host institution may already have this and allow the LinguaSnapp to use it. Otherwise it is annually chargeable. For an Android app to be published a development certificate is required, which is generated using Java development tools. See section 1.4 for creating the files on Windows.
A PhoneGap Build account is required to compile the app https://build.phonegap.com/people/sign_in ). There is a free account which is fine for compiling this app, in the 1 private repository allowed.

The source code for the mobile app is required. This is in the **Mobile** folder of the distribution pack. This needs to be extracted from the pack and put into a separate folder.  This not distributed as a Visual Studio 2012 solution, it is just a website, however VS2012 can be used to edit the files if required, just use Open Website and browse to the **Mobile** folder.

The URL of the webservice and web application is required during the mobile configuration.
Google Chrome is the recommended browser for JavaScript development tools, due to its easy mobile emulation, however most other browsers are OK.
If a new launch icon and splash screen is required then the design should be added in all the sizes and resolutions required for publication by Apple and Google. LinguaSnapp’s current graphics are in the **images/icon** directory, by way of example. There are online services that will allow you to do this easily, such as https://makeappicon.com/.

# Steps
1. Open the website using the text editor or Interactive Development Environment (IDE) of your choice. Open the **config.xml** file (in the root directory of the app). 
1. Within the <widget> tag change the **id, version, ios-CFBundleVersion** and **versionCode** attributes to the version numbers of your choice. These are used by the publishing app stores, **version** is the version number for display on the store, **versionCode** is used by Google Play as a kind of ‘build’ version, and **ios-CFBundleVersion** is used by Apple App Store for build versions. **versionCode** should be a single number and incremented each time a submission to Google Play is made. **id** is best formatted as a reversed Internet address, using the host institution’s web address as a base, e.g. edu.universityname.linguasnapp. This ID has to be unique within PhoneGap Build, so using a format like this helps ensure that.
1. Change the <name>, <description> and <author> tags to your choice. The name will be displayed on the app stores, however the description and author are not – they are for PhoneGap Build use.
1. If there are new app icons and/or splash screens then use them to replace the existing ones in the **images/icons** directory. Within the <platform> tags change the attributes in the <splash> or <icon> tags to look at the new graphics.
1. Within the <access> tag change the origin attribute to be the host name of the LinguaSnapp webservice.
1. If the LinguaSnapp logo to be used at the top of the app’s screen has been changed then open the **index.html** file in the root directory and search for **linguasnapplogopurple.png**. Replace this with the new logo name – it appears in several places in the file.
1. To change the text on the app’s ‘about’ screen scroll down to the <div> tag with the id of **about**.  This section contains the text for the about page, the existing text has been left in as an example. At the minimum the name of the city and the website URL should be changed.
1. To change the text on the app’s ‘registration’ screen scroll down to the <div> tag with the id of register.  This section contains the text for the registration page, the existing text has been left in as an example. At the minimum the note about being a University of Manchester student should be changed.
1. There are several places in **index.html** where the name LinguaSnapp appears. If the name is to be changed these should now be altered.
1. Open the _config.js_ file in the **scripts/data** directory. Find the **serverlocation** property (about line 15) and modify the location to point at the URL for your webservice.
1. Open the **populateDB.js** file in the **scripts/data** directory. Find the **appVersion** property (about line 15) and modify the version number to the number required. Note that this does not have to be the same as the version number in config.xml, or displayed on the app’s page in the app store. It is a version number to describe the app’s database, and tells the app to update the database if necessary (more details later). It is suggested that the first release should be 1.0.0.
1. Just below this line is where the descriptors and descriptor values are created for the mobile app. These values must match those in the database on the server, set up in part 1 of this installation guide. If the descriptors or descriptor values are going to be changed from the default then please read part 1, and in particular section 1.3 of part 1. Then read section 1.5 of this document for more information about changing descriptors in the mobile app.
1. In **index.html** in the root directory find the two ‘hidden’ <input> tags.  For the initial release the **mobile** field should be set to yes, and the **rebuild** field should be set to no. During testing these may need to be different values – the **mobile** field should be set to yes when testing on a mobile device, and no when testing on a browser. The **rebuild** field should be set to yes when the database on the mobile app needs to be completely deleted and regenerated (this will lose any current LinguaSnapp data on the mobile device). 
1. Details of extra steps/checks to do when releasing a new version of the app (not the initial version) are detailed in section 1.6.
1. Zip up all the mobile app files in the directory you are working in using the standard Windows zip. Upload these to PhoneGap Build. Build the app on PhoneGap Build. For creating Distribution versions (for the App Stores) then PhoneGap Build will need signing keys adding before it will build the app. The certificates and other files created in sections 1.3 and 1.4 will be needed for this. iOS apps also require signing keys for development versions of the app. Please note that the version of PhoneGap used in this Distribution Pack is the latest at the time of writing (September 2016). In the future PhoneGap Build may require that this version is upgraded to a new version and will inform the user of this when uploading the files. If this is the case then change the **phonegap-version** preference in the **config.xml** file in the root directory to the required version. 
1. Once the app has compiled download the resulting file (called **apk** file for Android and **ipa** for iOS). This can be done manually or via the QR code shown on PhoneGap Build. This file should then be either installed on the test device, or submitted to the App Store.
1. Apple App Store and Google Play have their own criteria for submitting apps which will have to be fulfilled before they are published. These include a variety of screenshots, cover blurb, rating details etc. It is the responsibility of the submitter to provide these.

# Creating iOS Certificates and p12 Files on Windows

# Creating Android Certificates on Windows

# Changing Descriptors and Descriptor Values

# Extra Steps for a New Release after the Initial Launch
