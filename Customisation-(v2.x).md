# Overview
All the files that can be customised to produce a particular "flavour" of the app are contained within a sub-directory within the "Customisations" root directory. It is possible to support multiple flavours within the same repository by added multiple sub-directories in the "Customisations" directory and creating Solution Configurations within Visual Studio to link to the appropriate files. [This video]() illustrates the process for adding a new flavour to the app.

**If you do not have a need for creating multiple flavours, you may simply edit the "Example" flavour that already exists which does not require adding Solution Configurations but simply involves editing the customisable files already in present for this flavour.**

## Limitations
The HTML files contained within the flavour directories are re-interpreted by the code rather than being displayed within a web page within the app. Consequently, this interpreter only understands a limited set of HTML tags. When editing these documents, developers must ensure they only use the supported HTML tags (listed in the unedited version of the documents for reference).

# Files and their Purpose
**about.html** -- this contains HTML-formatted text describing the app and the project.

## Icons