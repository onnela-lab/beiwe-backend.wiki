# Welcome to the Beiwe Documentation

If you find a mistake, would like wiki editing privileges, or have identified any other potential issue with the documentation you find in this wiki please post an issue on the [beiwe-backend issues page with a `documentation` tag](https://github.com/onnela-lab/beiwe-backend/labels/documentation), or you can email biblicabeiwe at gmail dot com.

Please make sure to include direct links to any pages you reference.

# Documentation for Software Developers and SysAdmins
### Deployment instructions

* [**Deployment instructions for a scalable Beiwe Cluster**](https://github.com/onnela-lab/beiwe-backend/wiki/Deployment-Instructions---Scalable-Deployment)

* [**Extra deployment instructions for non-IT-users**](https://github.com/onnela-lab/beiwe-backend/wiki/Beiwe-deployment-extra-information-for-non-IT-users):
Complementary guide to [Deployment instructions for a scalable Beiwe Cluster](https://github.com/onnela-lab/beiwe-backend/wiki/Deployment-Instructions---Scalable-Deployment) with extra help materials for non-IT-users setting up Beiwe.

* [**Advanced Configuration Options**](https://github.com/onnela-lab/beiwe-backend/wiki/Advanced-Beiwe%E2%80%90Backend-Settings) for Beiwe web-facing servers and data processing servers.

* [**Directions to (Re)Enable Last-Leg Encryption on Older Deployments**](https://github.com/onnela-lab/beiwe-backend/wiki/Enabling-%22Last-Leg-Encryption%22-On-Older-deployments.) Applies to all Elastic Beanstalk environments deployed before 2025-09-09.

* [**Upgrading Elastic Beanstalk from Python 3.8 to 3.12**](https://github.com/onnela-lab/beiwe-backend/wiki/Upgrading-Elastic-Beanstalk-from-Python-3.8-to-3.12):
The Python 3.12 update requires deploying and swapping to a new Elastic Beanstalk Environment technology stack, directions are here. (Relevant if your environment existed before or during January 2025.)

* [**Reduce Costs - Applying Data Compression To Historical Data and Running the Legacy iOS Data Recovery Script**](https://github.com/onnela-lab/beiwe-backend/wiki/Applying-Data-Compression-To-Historical-Data-and-Running-the-Legacy-iOS-Data-Recovery-Script)
Existing deployments should read these directions about running some important scripts.

* [**Adding Forest**](https://github.com/onnela-lab/beiwe-backend/wiki/Forest-setup) to your deployment

### Troubleshooting

* [**Tips For Local Beiwe Development**](https://github.com/onnela-lab/beiwe-backend/wiki/Tips-For-Local-Beiwe-Development):
Further directions for setting up to run the Beiwe Backend codebase on your computer. This can be either totally locally or hooked into a live Beiwe cluster deployment for debugging.

* [**Celery troubleshooting**](https://github.com/onnela-lab/beiwe-backend/wiki/Celery-troubleshooting) for problems with **data download/data processing, sending push notifications, or running Forest**

* [**Help! I'm Trying to Deploy and Something's Going Wrong!**](https://github.com/onnela-lab/beiwe-backend/wiki/Help!-I'm-Trying-to-Deploy-and-Something's-Going-Wrong!):
A periodically updated list of actions that system administrators will have to take in order to upgrade to newer versions of the Beiwe Backend.

### Push notifications

* [**Credential setup for push notifications**](https://github.com/onnela-lab/beiwe-backend/wiki/Firebase-Configuration) for your Beiwe Server.  These credentials are necessary to use advanced scheduling features.  Note that study participants who registered before these credentials are present will need to re-register.

* [**Survey Resends, The App Heartbeat, And Keepalive Notification**](https://github.com/onnela-lab/beiwe-backend/wiki/Survey-Notification-Resends,-The-App-Heartbeat,-and-KeepAlive-Notifications) - How The Beiwe Platform ensures your participants take surveys and stays running in the background.

### Data download API
* [**Data Download API**](https://github.com/onnela-lab/beiwe-backend/wiki/Data-Download-API) for raw/batched data



# Documentation for Researchers

Are you a researcher or study administrator using the Beiwe platform?  We merged the old wiki into this one to consolidate documentation in a single place.

* [**Digital Phenotyping**](https://github.com/onnela-lab/beiwe-backend/wiki/[Researchers]-Digital-phenotyping):
Some basic concepts and ideas.

* [**Beiwe Data Privacy and Security Manual**](https://github.com/onnela-lab/beiwe-backend/wiki/[Researchers]-Beiwe-Data-Privacy-and-Security):
This manual reviews types of data collected and security measures in place on the Beiwe Research Platform.

* [**Beiwe Research Administration Website Manual**](https://github.com/onnela-lab/beiwe-backend/wiki/[Researchers]-Beiwe-Research-Administration-Manual):
This manual is for study staff to learn how to operate the Beiwe back end, set up surveys -and enroll patients.

* [**Data Monitoring Using the Dashboard**](https://github.com/onnela-lab/beiwe-backend/wiki/[Researchers]-Monitoring-Data-Using-the-Dashboard): Instructions on how to monitor your data quality.

* [**Beiwe App Participant Manual for Android**](https://github.com/onnela-lab/beiwe-backend/wiki/[Researchers]-Android-Beiwe-App-Participant-Manual):
This manual is for the installation and use of the Beiwe Android app.

* [**Beiwe App Participant Manual for iOS**](https://github.com/onnela-lab/beiwe-backend/wiki/[Researchers]-iOS-Beiwe-App-Participant-Manual):
This manual is for the installation and use of the Beiwe iOS app.

* [**Summary Statistics**](https://github.com/onnela-lab/beiwe-backend/wiki/[Researchers]-Summary-Statistics):
Summary statistics examples and descriptions.

* [**Beiwe Troubleshooting and FAQs**](https://github.com/onnela-lab/beiwe-backend/wiki/[Researchers]-FAQs-and-Beiwe-Troubleshooting):
Common troubleshooting solutions.

* [**Using mano**](https://github.com/onnela-lab/beiwe-backend/wiki/[Researchers]-Using-mano):
Library for writing applications that interact with the Beiwe Research Platform.

* [**Passive Data**](https://github.com/onnela-lab/beiwe-backend/wiki/[Researchers]-Passive-Data):
Passive data descriptions, with examples, collected by Beiwe.

* [**Active Data**](https://github.com/onnela-lab/beiwe-backend/wiki/[Researchers]-Active-Data):
Active data descriptions, with examples, collected by Beiwe.

* [**Supported Data Streams**](https://github.com/onnela-lab/beiwe-backend/wiki/[Researchers]-Supported-Data-Streams):
Support data steams based on operating system.

* [**API for Tableau**](https://github.com/onnela-lab/beiwe-backend/wiki/Tableau-API), which provides **Forest-output Summary Statistics and Data Quantity Statistics**



### Miscellaneous

* [**Android Data Upload**](https://github.com/onnela-lab/beiwe-backend/wiki/Android-Data-Upload):
Details on how the Beiwe Android app creates data files and uploads them to the server.

* [**Data batching and indexing details**](https://github.com/onnela-lab/beiwe-backend/wiki/Data-batching-and-indexing-details):
Description of what Beiwe does to raw data files (uploaded from the Android and iOS apps) before it reaches you.

* [**Scalability**](https://github.com/onnela-lab/beiwe-backend/wiki/Scalability):
Description of Beiwe's server architecture and how that architecture is designed for scalability and downtime tolerance.

* [**Android missing data investigation and fixes**](https://github.com/onnela-lab/beiwe-backend/wiki/Android-missing-data-investigation-and-fixes): Description of what we did in March 2018-May 2018 to investigate the problems of missing data and missing survey notifications on Android phones.  Includes explanations of what we believe the root causes were, what we looked at, what we fixed, and what we didn't fix.

* [**App Markdown support**](https://github.com/onnela-lab/beiwe-backend/wiki/App-Markdown-support):
Some customizable text in the Android and iOS apps (mainly the text of survey questions) can be formatted using Markdown syntax.  This page describes which text boxes support formatting and how to use Markdown within Beiwe.

* [**Survey JSON spec**](https://github.com/onnela-lab/beiwe-backend/wiki/Survey-JSON-spec):
Specification for how the web app saves surveys as JSON files and transmits them to the app.
