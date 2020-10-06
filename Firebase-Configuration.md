## What Is Firebase and Why do I need it?
Firebase is one of the push notification platforms for iOS and Android.  When running the data processing component of the Beiwe Backend you need to set up a Firebase account and authorize your backend servers to send push notifications to the apps.

This addition is necessary due to iOS and Android system design changes that have occurred since the Beiwe project's inception. Consistent background task operations have become less and less reliable with no fully reliable option existing at this time. Push notifications allow us to gain some ground back, and specifically solve issues with survey notifications.

# Setup Directions:
1. Create a firebase account at https://firebase.google.com/ Firebase is operated by Google and requires a Google account.

2. Create a Firebase project.  There should be an obvious button if you go to the console.

    a. You do not need to enable Google Analytics, but you can if you want.  Beiwe already uses a different platform for error reports on Android and iOS.

3. Generate a private key for your account:

    a. In the Firebase console, open Settings > Service Accounts.

    b. Click Generate New Private Key, then confirm by clicking Generate Key, it will download your credential file.

    c. Make sure to save a copy of your key somewhere secure.

    d. If you are running a single server deployment place this file in the root of the beiwe-backend repository with the name 
`firebase_cloud_messaging_credentials.json`

    e. If you are running a cluster deployment and using the launch script you place the file in the `environment_configuration` folder as 
`NAME_OF_ENVIRONMENT_firebase_credentials.json`.  If your environment's name is "Beiwe" it would be `Beiwe_firebase_credentials.json`.

4. Go to your project settings by clicking the gear in the top left when logged into your Firebase project and going to 'Project settings' in the menu that appears.

    a. Scroll down to 'Your apps' and click the 'Add app' button. Select the operating system you want your users to use. You may have to complete this process multiple times for each operating system.

    b. When adding an **Android** app enter `org.beiwe.app` for the package name. For **iOS** enter `harvard.lab.onnela.beiwe.ios` for the bundle ID.