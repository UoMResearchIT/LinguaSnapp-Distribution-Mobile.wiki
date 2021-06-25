# Prerequisites
1. Download Visual Studio (Windows) or Visual Studio for Mac (MacOS).
1. Configure installation to install the "Mobile development with .NET" workload

This will install the Microsoft Xamarin framework with which the app is built.

# Solution Structure
The source code is split into two main directories "Customisations" and "LinguaSnapp". The former contains all the parts of the source code that can be altered to customise brand, colours, text, legal documents, server endpoints and picker choices. The latter contains the rest of the code of the app which will likely be left unchanged.

## Visual Studio Solution Projects
Upon opening the "LinguaSnapp.sln" solution file, you will see three separate projects:
1. "LinguaSnapp" -- this is a .NET standard 2.0 library which contains cross-platform code used by both the Android and iOS versions of the app.
1. LinguaSnapp.Android -- this is a .NET project which contains code only executed on the Android platform. It is the entry point for the Android version of the app.
1. LinguaSnapp.iOS-- this is a .NET project which contains code only executed on the iOS platform. It is the entry point for the iOS version of the app.

# Building for Android
To build the solution to run on an Android device for testing, use the following choices from the drop-downs in the Visual Studio menu:
- Solution Configuration = Example-Debug
- Solution Configuration = Any CPU
- Startup Project = LinguaSnapp.Android

To build the solution for the Google Play Store, use the following choices from the drop-downs in the Visual Studio menu:
- Solution Configuration = Example-Release
- Solution Configuration = Any CPU
- Startup Project = LinguaSnapp.Android

