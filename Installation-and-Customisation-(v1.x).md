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
The host institution’s IT department may already be able to create certificates and profiles if they have an Apple Developer account. These instructions are here for those that are not able to. PhoneGap Build requires a provisioning profile and a ‘p12’ file. An Apple Developer certificate is required for both these.

iOS certificates can be created on Windows, no need for a Mac. This has been tested on a 64-bit version of Windows, it may not work on a 32-bit version.

1. Install OpenSSL (Win 64) and go to the Command Prompt.
1. `cd c:\OpenSSL-Win64\cert`
1. `set RANDFILE=C:\OpenSSL-Win64\cert\.rnd`
1. `set OPENSSL_CONF=C:\OpenSSL-Win64\bin\openssl.cfg`
1. **For a development certificate**
    1. `..\bin\openssl req -nodes -newkey rsa:2048 -keyout private_key.key -out cer_sign_request.csr`
    1. Important to remember the password!
    1. Get the development cert from Apple Developer site by uploading the certificate request just created.
1. **For a distribution certificate**
    1. Repeat step 5 but make sure the certificate downloaded is for Distribution, and name it differently from the development certificate. Remember to call the files produces in 7 and 8 by a different name (e.g. ios_distribution.cer).
1. `..\bin\openssl x509 -in ios_development.cer -inform DER -out ios_development.pem -outform PEM`
1. `..\bin\openssl pkcs12 -export -inkey private_key.key -in ios_development.pem -out ios_development.p12`

PhoneGap Build requires the p12 file. It also requires a provisioning profile which is also got from Apple Developer site (requires the cert first!). PhoneGap Build’s password for unlocking the build should be the same as entered in step 5.

# Creating Android Certificates on Windows
Install the Java JDK and go to the command prompt.
`keytool -genkey -v -keystore <keystore_name>.keystore -alias <alias_name> -keyalg RSA -keysize 2048 -validity 10000`

Remember the passwords, they will be used on PhoneGap Build. **Save the keystore file somewhere safe along with the password. If you lose the keystore or its password then you will not be able to update your app on the Google Play Store!**

# Changing Descriptors and Descriptor Values
The descriptors and descriptor values in the mobile app must match those in the webservice’s database, otherwise the webservice will not be able to find the correct record to create. After the initial release of the mobile app it is important to never delete or change any of the existing descriptors or values when making another release, as not every user will update the app, and so will still be trying to use the old values.

If only the descriptor values are to be changed (not the descriptors themselves) then open the **populateDB.js** file in the **scripts/data** folder and go to the “**descriptor_values**” property within the **descriptorData** object (about line 55). The **id** attribute should be unique and the **descriptor_id** attribute should be the same as the **id** attribute for the associated descriptor (e.g. the **id** of the Alphabet descriptor is 2, so therefore the **descriptor_id** of all alphabet values should be 2).  The value_code should be unique and should match the code within the webservice’s database. It should start with the 2 characters of the descriptor’s code. **sequence_no** is a number that determines the position this value appears on the drop-down list. **active** determines whether this value should be shown on the drop-down list, and is a way of removing the value from selection without actually deleting it from the app.

It is not recommended to change or add any descriptors.  However if they are to be changed then this requires the assistance of a JavaScript and HTML programmer. First go to the “**descriptors**” property within the **descriptorData** object. Change the entries in the table to match those within the webservice’s database. The **id** attribute must be unique and the **code** attribute must match that within the other database. The **other, multi-select** and **if_yes_display** attributes are currently ignored. The programmer will need to find the app’s entry box for the descriptor to remove/change in the **index.html** file within the root directory. They are mostly <select> tags, and the <label> for the <select> is the displayed prompt. The name of the <select> should be noted prior to deletion/change, and that name should then be searched for in the JavaScript in the **scripts/presentation** directory and also the **scripts/business** directory. The programmer should be able to work out from the code and comments how to change the code to display and record the new descriptor.  A full explanation is beyond the scope of this document.   

# Extra Steps for a New Release after the Initial Launch
These are extra checks to make if releasing a new version after the initial launch of LinguaSnapp.
1. If there are database changes for the mobile app itself then make it in **scripts/data/populateDB.js**. 
    1. If all that is changing is adding/updating a descriptor value then just update the version number at the top of the same file. This will do the insert/update fine.
    1. If the structure of any table needs to change (i.e. create/alter type statements) then also set the value of the hidden input labelled ‘rebuild’ in index.html to ‘yes’. Note: this deletes any existing tables (and data) and completely rebuilds, so a warning on the App Store’s release text might be useful.
1. Look in **scripts/data/config.js** and make sure that the app is pointing at the correct server (the location is defined in a property of the class near the top of the page).
1. Look in **index.html** and make sure that the hidden input labelled ‘mobile’ is set to ‘yes’.
1. Update the version number in the **config.xml** file and if necessary the **scripts/data/populateDB.js** file (in the source code). Note: These two version numbers refer to different things: In **config.xml** this is the version number that appears on the app stores. In **populateDB.js** this is the API version. They don’t have to be in synchrony. If the populateDB version is updated then remember to update the webservice to check for this version number too.
1. Zip up the source files then upload to PhoneGap Build and compile the app for Android and iOS. This now uses PhoneGap version cli-5.2.0, so is probably the best version to compile it with. However if you have time update to the latest version of PhoneGap – but test for breaking changes.