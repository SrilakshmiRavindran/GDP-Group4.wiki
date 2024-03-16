
*****Tools/Services Used:*****
***Android Studio:*** Integrated Development Environment (IDE) for Android app development.
Firebase: Backend-as-a-Service (BaaS) platform provided by Google, utilized for real-time database, authentication, cloud messaging, and hosting.

***Directions to Set Up Development Environment:***
***Install Android Studio:***

1.Download and install Android Studio from the official website: Android Studio Download.

2.Follow the installation instructions provided for your operating system (Windows, macOS, Linux).

***Configure Firebase:***

1.Create a Firebase project on the Firebase Console.

2.Follow the instructions to add your Android app to the Firebase project.

***Here's a detailed explanation of how to add your Android app to Firebase:***

***Create a Firebase Project:***

1.Go to the Firebase Console.

2.Click on the "Add Project" button.

3.Enter your desired project name and select your preferred Google Analytics account for this project (if applicable).

4.Click on "Continue" and follow the on-screen instructions to set up your Firebase project.

***Add Android App to Firebase Project:***

1.After creating your Firebase project, you'll be redirected to the project dashboard.

2.Click on the "Android" icon to add an Android app to your Firebase project.

3.You'll be prompted to register your app by providing the package name of your Android app (e.g., com.example.myapp).

4.Optionally, you can also provide the app nickname for better identification (this is not necessary but can be helpful if you have multiple apps).

5.Click on "Register App" to proceed.

***Download google-services.json File:***

1.After registering your Android app, Firebase will prompt you to download the google-services.json configuration file.

2.Click on the "Download google-services.json" button.

3.Save the google-services.json file to a location on your local machine.

***Place google-services.json in Your Android Project:***

1.Open your Android Studio project.

2.Navigate to the app module directory within your project's directory structure.

3.Copy the downloaded google-services.json file into the app module directory.

4.Ensure that the file is placed directly inside the app module directory, not within any subdirectories.

5.Android Studio will automatically recognize this file and configure your project with the necessary Firebase services.

***Sync Gradle and Verify Configuration:***

1.Once you've added the google-services.json file to your project, sync your project with Gradle by clicking on the "Sync Now" link that appears in the toolbar or by navigating to File -> Sync Project with Gradle Files.

2.Gradle will process the google-services.json file and configure your project with Firebase services such as Firebase Authentication, Firebase Realtime Database, Firebase Cloud Messaging, etc.

***Verify Configuration:***

1.After syncing Gradle, ensure that there are no errors in the build process.

2.Check the Gradle Console for any error messages related to Firebase configuration.

3.You can also verify the Firebase configuration by looking at the build.gradle files in your project to ensure that the Firebase dependencies have been correctly added.

4.Download the google-services.json file and place it in the app module directory of your Android project.

***Directions to Run the Code for Testing:***
***Open the Project in Android Studio:***

1.Launch Android Studio.

2.Select "Open an existing Android Studio project" and navigate to the directory where you cloned or downloaded the project.

3.Open the project in Android Studio.

***Build and Run the Project:***

1.Once the project is loaded in Android Studio, sync the project with Gradle if prompted.

2.Select the target device (either a physical device connected via USB debugging or an emulator).

3.Click on the "Run" button in Android Studio to build and run the project on the selected device.

***Test the Functionality:***

1.Test the various features and functionalities of the wholesale system app, including user authentication, data retrieval from Firebase Realtime Database, CRUD operations, etc.

2.Ensure that all features work as expected and handle different scenarios gracefully.
