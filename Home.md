# Welcome to the Beiwe Documentation

If you find a mistake, would like wiki editing privileges, or have identified any other potential issue with the documentation you find in this wiki please post an issue on the [beiwe-backend issues page with a `documentation` tag](https://github.com/onnela-lab/beiwe-backend/issues?q=is%3Aissue+is%3Aopen+label%3Adocumentation), or you can email biblicabeiwe at gmail dot com.  Please make sure to include direct links to any pages you reference.

### Researchers

* [**Researcher Landing Page**](https://github.com/onnela-lab/beiwe-backend/wiki/[Researchers]-Home):
Are you a researcher or study administrator using the Beiwe platform?  We merged the old wiki into this one to consolidate documentation in a single place.

### Deployment instructions

* [**Deployment instructions for a scalable Beiwe Cluster (recommended)**](https://github.com/onnela-lab/beiwe-backend/wiki/Deployment-Instructions---Scalable-Deployment):
Somewhat more complex than the single server AMI, but strongly recommended.

* [**Deployment instructions for individual servers**](https://github.com/onnela-lab/beiwe-backend/wiki/Deployment-instructions):
How to set up your own Beiwe deployment on Amazon Web Services as a single server.

* [**Extra deployment instructions for non-IT-users**](https://github.com/onnela-lab/beiwe-backend/wiki/Beiwe-deployment-extra-information-for-non-IT-users):
Complementary guide to [Deployment instructions](https://github.com/onnela-lab/beiwe-backend/wiki/Deployment-instructions) with extra help materials for non-IT-users setting up Beiwe (single server or cluster of servers) for the first time. 

* [**Tips For Local Beiwe Development**](https://github.com/onnela-lab/beiwe-backend/wiki/Tips-For-Local-Beiwe-Development):
Further directions for setting up to run the Beiwe Backend codebase on your computer. This can be either totally locally or hooked into a live Beiwe cluster deployment for debugging.

* [**Upgrading from Python 2 to 3**](https://github.com/onnela-lab/beiwe-backend/wiki/Upgrading-from-Python-2-to-3):
Instructions on how to update a scalable Beiwe cluster from Python 2.7 to 3.6.

* [**Adding Forest**](https://github.com/onnela-lab/beiwe-backend/wiki/Forest-setup) to your deployment

### Troubleshooting
* [**Celery troubleshooting**](https://github.com/onnela-lab/beiwe-backend/wiki/Celery-troubleshooting) for problems with **data download/data processing, sending push notifications, or running Forest**

* [**Help! I'm Trying to Deploy and Something's Going Wrong!**](https://github.com/onnela-lab/beiwe-backend/wiki/Help!-I'm-Trying-to-Deploy-and-Something's-Going-Wrong!):
A periodically updated list of actions that system administrators will have to take in order to upgrade to newer versions of the Beiwe Backend.

### Push notifications

* [**Credential setup for push notifications**](https://github.com/onnela-lab/beiwe-backend/wiki/Firebase-Configuration) for your Beiwe Server.  These credentials are necessary to use advanced scheduling features.  Note that study participants who registered before these credentials are present will need to re-register.

### Data download API
* [**Data Download API**](https://github.com/onnela-lab/beiwe-backend/wiki/Data-Download-API) for raw/batched data

### Miscellaneous

* [**Android Data Upload**](https://github.com/onnela-lab/beiwe-backend/wiki/Android-Data-Upload):
Details on how the Beiwe Android app creates data files and uploads them to the server.

* [**Data batching and indexing details**](https://github.com/onnela-lab/beiwe-backend/wiki/Data-batching-and-indexing-details):
Description of what Beiwe does to raw data files (uploaded from the Android and iOS apps) to sort data by timestamp, reformat columns, etc.  This happens _before_ the Data Analysis Pipeline runs.

* [**Scalability**](https://github.com/onnela-lab/beiwe-backend/wiki/Scalability):
Description of Beiwe's server architecture and how that architecture is designed for scalability and downtime tolerance.

* [**Android missing data investigation and fixes**](https://github.com/onnela-lab/beiwe-backend/wiki/Android-missing-data-investigation-and-fixes): Description of what we did in March 2018-May 2018 to investigate the problems of missing data and missing survey notifications on Android phones.  Includes explanations of what we believe the root causes were, what we looked at, what we fixed, and what we didn't fix.

* [**App Markdown support**](https://github.com/onnela-lab/beiwe-backend/wiki/App-Markdown-support):
Some customizable text in the Android and iOS apps (mainly the text of survey questions) can be formatted using Markdown syntax.  This page describes which text boxes support formatting and how to use Markdown within Beiwe.

* [**Survey JSON spec**](https://github.com/onnela-lab/beiwe-backend/wiki/Survey-JSON-spec):
Specification for how the web app saves surveys as JSON files and transmits them to the app.
