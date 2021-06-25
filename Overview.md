<p align="center">
<img src="images/logo.png" width="320"/>
</p>

LinguaSnapp is a project originally based at the University of Manchester (UoM) which crowdsources photographs of signs, posters and leaflets in more than one language from around Manchester. This data was then be used to produce a ‘linguistic landscape’ of the city.  This app is the original mobile app slightly altered for distribution to other institutions. The alterations consist of changes to endpoints, authentication mechanisms and legal documents, which had originally used UoM’s own in-house systems and policies.

LinguaSnapp consists of 3 linked pieces of software; a mobile app (Android and iOS) for taking the pictures and recording accompanying description information, a webservice for managing the uploading of these pictures and a web application for searching and displaying this information on an interactive map. The web application also contains administrative pages for editing the data, publishing the images to the website and managing the mobile app users.

The mobile app initially requires the user to register with the backend server. They optionally can send their email address and tick a box asking if they want to be on the project’s mailing list (default is no). They are required to enter a password.
The web service and web applications should ideally be protected using a secure TLS/SSL certificate as users will be sending passwords over the connection. 

The web application has two sections:

Section 1: This section is the public-facing part of the website and has a map to allow users to search the database.  

Section 2: This section is the administration area of the website, where LinguaSnapp project members manage the uploaded photos and data, and also manage the mobile app users and the ‘editors’ (usually students at UoM) who can only access the data editing pages.

For more information, contact the the Multilingual Manchester team at UoM (mlm@manchester.ac.uk).