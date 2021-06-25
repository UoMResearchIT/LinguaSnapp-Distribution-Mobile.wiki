# Producing an Android App Bundle (AAB) for Google Play
Android apps can be exported in two different formats APK and AAB. The latter bundle format is the preferred choice for Google Play distribution and is set as the default packaging format with the LinguaSnapp.Android project property pages within Visual Studio (right click the project and choose "Properties" to access these pages).

An AAB can be produced and signed with your developer certificate all from within Visual Studio without needing to use the command line.

## Archiving
To produce an AAB, right click on your LinguaSnapp.Android project in Visual Studio and click "Archive". The Archive Manager will open and your AAB will be created.

## Signing and Distribution
Google Play app bundles must be signed with a developer certificate (keystore) to be accepted. This verifies that the bundle came from the original developer. To sign your AAB, select the AAB in the Archive Manager within Visual Studio and click "Distribute".

Here you have a choice of either connecting your Google Play developer account directly to Visual Studio or to export the signed AAB as a separte file you can upload via the Google Play web interface ("Ad Hoc" option). As we use the latter, we describe the steps here. After clicking "Ad-Hoc" You will be shown a list of keystores Visual Studio knows about with which you can sign your app. You can either select and existing keystore, import one you have elsewhere or create a new one. Once you have chosen your keystore you will be prompted for its password and a location to save the AAB to on your system.

**Important: If you create a new keystore, Visual Studio will save it somewhere like "C:\Users\<you>\AppData\Local\Xamarin\Mono for Android\Keystore\<alias_name>". You will want to copy this keystore somewhere safe and protect it along with its password. To publish an update to the app you need to sign it with the same keystore used to sign the original so you will need to carefully manage the keystore and its password for future updates.**

# Producing an iOS App Store Package (IPA) for Apple App Store
By default, the "Example-Release" Solution Configuration for the Visual Studio solution will automatically build an IPA for upload to the App Store as specified in the LingauSnapp.iOS project properties.

## Signing Certificates
The IPA must be signed with your Apple Developer Programme **Distribution** certificate. This is **not the same** as your developer certificate which you will have used for debugging. **The private key associated with the distribution certificate must be installed on the Mac you are using to compile the application. Furthermore you must have a distribution provisioning profile installed into XCode.** For help on how to set these up you can consult the [Xamarin Documentation](https://docs.microsoft.com/en-us/xamarin/ios/deploy-test/app-distribution/app-store-distribution/publishing-to-the-app-store?tabs=windows).