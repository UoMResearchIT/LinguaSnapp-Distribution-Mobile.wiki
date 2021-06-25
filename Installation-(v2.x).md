# Prerequisites
1. Download Visual Studio (Windows) or Visual Studio for Mac (MacOS).
1. Configure installation to install the "Mobile development with .NET" workload

This will install the Microsoft Xamarin framework with which the app is built.

# Solution Structure
The source code is split into two main directories "Customisations" and "LinguaSnapp". The former contains all the parts of the source code that can be altered to customise brand, colours, text, legal documents, server endpoints and picker choices. The latter contains the rest of the code of the app which will likely be left unchanged.

## Visual Studio Solution Projects
Upon opening the "LinguaSnapp.sln" solution file, you will see three separate projects:
1. **LinguaSnapp** -- this is a .NET standard 2.0 library which contains cross-platform code used by both the Android and iOS versions of the app.
1. **LinguaSnapp.Android** -- this is a Xamarin.Android project which contains code only executed on the Android platform. It is the entry point for the Android version of the app.
1. **LinguaSnapp.iOS** -- this is a Xamarin.iOS project which contains code only executed on the iOS platform. It is the entry point for the iOS version of the app.

# Building for Android
To build the solution to run on an Android device or emulator for testing, use the following choices from the drop-downs in the Visual Studio menu:
- Solution Configuration = Example-Debug
- Solution Platform = Any CPU
- Startup Project = LinguaSnapp.Android

To test on a real device, you will need to ensure that you have a compatible Android device plugged into your machine with USB debugging enabled. To test on an emulator, you will need to make sure you have created a suitable emulator via the Android Virtual Device Manager. More information can be found in the [Xamarin Documentation](https://docs.microsoft.com/en-us/xamarin/android/deploy-test/debugging/).

To build the solution for the Google Play Store, use the following choices from the drop-downs in the Visual Studio menu:
- Solution Configuration = Example-Release
- Solution Platform = Any CPU
- Startup Project = LinguaSnapp.Android

For more information on packaging see [this page](https://github.com/UoMResearchIT/LinguaSnapp-Distribution-Mobile/wiki/Packaging).

# Building for iOS
**Compilation of the app for iOS must be performed by a machine running MacOS which has XCode installed.** If you are running Visual Studio on Windows, you can establish a remote connection between your Windows machine and your Mac by following the [Xamarin Documentation](https://docs.microsoft.com/en-us/xamarin/ios/get-started/installation/windows/connecting-to-mac/).

It it not possible to use Visual Studio on Windows to test on a physical iOS device but it is possible to test the app on an iOS Simulator via a remote connection to your build Mac. Using Visual Studio for Mac on MacOS, it is possible to both test on the simulator as well as physical devices. To build the solution to run on an iOS device, use the following choices from the drop-downs in the Visual Studio menu:
- Solution Configuration = Example-Debug
- Solution Platform = iPhone
- Startup Project = LinguaSnapp.iOS

To build the solution to run on an iOS simulator, use the following choices from the drop-downs in the Visual Studio menu:
- Solution Configuration = Example-Debug
- Solution Platform = iPhoneSimulator
- Startup Project = LinguaSnapp.iOS

To test on an iOS simulator, you will need to ensure that you have created a compatible simulator via XCode on your Mac.

To test on a physical device, you will need to make sure you have:
1. Registered the UUID of the device with your Apple Developer Programme.
1. Added your App ID to the Apple Developer Programme.
1. Created a Developer Signing Certificate via the Apple Developer Programme.
1. Created a Provisioning Profile for the app which includes:
    1. Your developer certificate
    1. Your app ID
    1. You device ID
1. Downloaded the provisioning profile to your Mac and installed it in XCode.

You can change the provisioning profile used to sign the app by right clicking on the LinguaSnapp.iOS project and choosing "Properties". Within the property pages there is a page concerned with code signing where you can choose the appropriate provisioning profile.

**The iOS Simulator does not simulate the camera. As such it is not possible to test the iOS version on an iOS simulator unless the code is temporarily modified to bypass the call to the camera.**

To build the solution for the App Store, use the following choices from the drop-downs in the Visual Studio menu:
- Solution Configuration = Example-Release
- Solution Platform = iPhone
- Startup Project = LinguaSnapp.iOS

For more information on packaging see [this page](https://github.com/UoMResearchIT/LinguaSnapp-Distribution-Mobile/wiki/Packaging).
