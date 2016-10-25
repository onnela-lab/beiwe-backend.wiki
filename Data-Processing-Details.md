Before the Data Access API can provide researchers with their data everything uploaded by the apps must be processed and indexed.


## Data Processing provides the following data guarantees:
* All data are ensured to be sorted based on timestamp. (The app very occasionally produces out-of-sequence data points.)
* All data are guaranteed to have the first two columns contain a human-readable timecode (in UTF, to avoid ambiguity) in addition to original unix millisecond timestamp.
* All data are "binned" into the hour that they were recorded in so that data can be queried for on an hourly basis.


## Data fixes
There are several "fixes" to various data streams. These include missing data components, values stored outside of the file in the original data set (for example in the file name), and incorrectly formatted data from the original source.
* The Survey Timings data stream has the survey ID inserted into the lines, it is uploaded with the survey ID in the file name.
* The Call Log data stream does not conform to the timestamping and associated column names of the other data, and is therefore corrected.
* Device Identifiers does have millisecond precision in its timestamp, and the timestamp is pulled out of the file name.
* Wifi scans all occur within the same instant (the data stream is a snapshot of the current local wifi networks) and was originally included in the file name, that timestamp needs to be inserted into every data point.
* The (Android) App Log was originally an unstructured development tool, but it proved useful and was transitioned into a data stream.  Fixes include file creation time inserted as a data point, certain necessary data points that are purely for development debugging are dropped, and (fixed in newer versions of the app) missing timestamps of any log messages are inserted in order to maintain consistency.

## Operation
As files are uploaded and re-encrypted for storage on AWS S3 they are added to a database of to-be-processed files. Data processing is scheduled to run hourly, on all files noted in that database.  These files are pulled from S3, fixes are applied, order is enforced, and then data are merged and deduplicated (see operational detail below) with any coincident data that was already available via the Data Download API.  When there are no more entires in the database of to-be-processed files operations cease until they are restarted at the start of the next hour.

## Important Operational Details
* In addition to other Data guarantees all data is _deduplicated_.  This occurs on a line by line basis for each hourly file of every data stream.  The result is that if there is an operational error and an uploaded file gets processed more than once, the output of data processing will be the same as if that file were only processed once.  This deduplication process has no impact on the actual contents of data streams under normal conditions.  This guarantee is not global throughout the historical data set, it was added as a developer feature in June of 2016 to reduce the difficulty of recovering from operational failures due to low memory conditions on the Beiwe server.

* While data processing executes new files will continue to be uploaded and added to the database of to-be-processed files. This effectively allows data processing to run off of a buffer, and so allows continuous operation until all the files have been processed.

• Under situations of load, where more data is uploaded than can be processed in real time, the processing will complete during off-peak times of day.  This pattern is common during the early evening, when people in studies return home from work, where the app then uploads data that it may not have been able to upload throughout the course of the day.  This is one of the reasons it is difficult to guarantee when a given user's data will be processed and available for download.

