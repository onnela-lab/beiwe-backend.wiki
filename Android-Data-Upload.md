## File creation frequency and data upload frequency

The App Settings page for each study has two checkboxes titled "Create new data files frequency" and "Upload data files frequency."

*   **Create new data files frequency**: most of the passive data streams (GPS, accelerometer, power state, phone calls, text messages, Bluetooth, and the debug log) are written to open log files, and this setting controls how frequently the current log files are closed and new log files are created.

    This setting was more important when Beiwe was first created, because back then, researchers would download the raw data files created by the phone, so this setting controlled the duration of the log files that the researchers saw.  But now that the backend repackages raw data files into hour-long chunks for researchers to download, this setting doesn't affect the data the researchers see.

    It's probably best to set this to some value between 5 minutes (300s) and 1 hour (3600s).  Below 5 minutes, there would be so many files created that it may slow down the data upload.  Above 1 hour, the delay in uploading data starts to become significant, because data files only get uploaded after they're closed.

    This setting doesn't affect audio recordings, survey answers, or survey timings files, because those are created when the participant starts an audio recording or survey, and they're closed when a participant ends the audio recording or survey.  This setting also doesn't affect the WiFi log, because the WiFi logger just creates a new WiFi log file every time Beiwe runs a WiFi scan; so the separate setting "WiFi log frequency" controls how often new WiFi log files are created.

* **Upload data files frequency** controls how often Beiwe tries to upload

## Allowing data upload over a cellular data plan

On the App Settings page for each study, there's a checkbox titled "Allow data upload over a cellular data plan."

* **The default behavior (box unchecked)** is that the app will upload data only when the phone is connected to WiFi.  This is the default option because the data files (especially accelerometer data files) can be very large, and we're concerned about overusing a study participant's cellphone plan and incurring extra costs for them.

* **If the box is checked**, the app will upload data when the phone has an internet connection, regardless of whether that connection is WiFi or cellular data.  A phone only has one type of internet connection at a time, and phone behavior (set by phone manufacturers) is usually to prioritize connecting to a known WiFi network over connecting to a cellular network.  So with "allow data upload over a cellular data plan" checked, Beiwe will upload over WiFi if WiFi is available, and upload over cellular data if WiFi is not available.

The advantage of allowing data upload over a cellular network is that the participant's data are sometimes uploaded faster.  Some participants only have their phones connect to WiFi at home, which is why we see a large spike in data upload volume around 6pm on weekdays, when many people get home from work.  However, because of the extra data costs that Beiwe could incur for the participant, we recommend only enabling upload over cellular data for studies that either:

1. Do not record accelerometer data (since that's most of the data volume), or

2. Involve the study paying for the participant's data plan.

This checkbox only affects uploading data files; it doesn't affect other internet operations, including registering a phone for a new participant, resetting a password, or the participant viewing their own data.  Those functions involve a negligible amount of data transfer, so those are always allowed to happen over WiFi or cellular data, regardless of whether the checkbox is checked.