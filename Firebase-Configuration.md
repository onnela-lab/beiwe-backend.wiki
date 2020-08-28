Firebase Configuration

To set up Firebase for your project you must do the following:
1. Create a Firebase project if you have not already: https://firebase.google.com/docs/admin/setup#set-up-project-and-service-account
2. Install the Firebase SDK: `sudo pip install firebase-admin`
3. Initialize the SDK and generate a private key for your account: https://firebase.google.com/docs/admin/setup?authuser=1#initialize-sdk
4. Go to your project settings by clicking the gear in the top left when logged into your Firebase project and clicking 'Project settings' in the menu that appears

    a. Scroll down to 'Your apps' and click the 'Add app' button. Select the operating system you want your users to use. You may have to complete this process multiple times for each operating system.

    b. If setting up an Android app, the package name is 'org.beiwe.app'. For iOS the bundle ID is 'harvard.lab.onnela.beiwe.ios'