# Beiwe Documentation

* [**Deployment instructions for individual servers**](https://github.com/onnela-lab/beiwe-backend/wiki/Deployment-instructions):
How to set up your own Beiwe deployment on Amazon Web Services as a single server.

* [**Deployment instructions for a scalable Beiwe Cluster (recommended)**](https://github.com/onnela-lab/beiwe-backend/wiki/Deployment-Instructions---Scalable-Deployment):
Somewhat more complex than the single server AMI, but strongly recommended.

* [**Extra deployment instructions for non-IT-users**](https://github.com/onnela-lab/beiwe-backend/wiki/Beiwe-deployment-extra-information-for-non-IT-users):
Complementary guide to [Deployment instructions](https://github.com/onnela-lab/beiwe-backend/wiki/Deployment-instructions) with extra help materials for non-IT-users setting up Beiwe (single server or cluster of servers) for the first time. 

* [**Help! I'm Trying to Deploy and Something's Going Wrong!**](https://github.com/onnela-lab/beiwe-backend/wiki/Help!-I'm-Trying-to-Deploy-and-Something's-Going-Wrong!):
A periodically updated list of actions that system administrators will have to take in order to upgrade to newer versions of the Beiwe Backend.

* [**How to Run Beiwe Locally**](https://github.com/onnela-lab/beiwe-backend/wiki/How-to-Run-Beiwe-Locally):
Directions for setting up to run the Beiwe Backend codebase on your computer. This can be either totally locally or hooked into a live Beiwe cluster deployment for debugging.

* [**Upgrading from Python 2 to 3**](https://github.com/onnela-lab/beiwe-backend/wiki/Upgrading-from-Python-2-to-3):
Instructions on how to update a scalable Beiwe cluster from Python 2.7 to 3.6.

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

### Deprecated

* [**Data Analysis Pipeline setup and update instructions**](https://github.com/onnela-lab/beiwe-backend/wiki/Data-Analysis-Pipeline-setup-and-update-instructions):
How to update the code that gets run automatically or manually as part of the Data Analysis Pipeline.  The Pipeline runs the code in the [Beiwe-Analysis repo](https://github.com/onnela-lab/Beiwe-Analysis).
