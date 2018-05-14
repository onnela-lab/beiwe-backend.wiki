## What makes the Android app's BackgroundService stop running?

1. **The app crashes.**  To solve this, we fixed the Crash Handler restart alarm.  We had previously built code to restart the app if it crashed, but there was a bug in the way we were telling it to restart, so it wasn't working.  We fixed this in [commit 1a6c0e8](https://github.com/onnela-lab/beiwe-android/commit/1a6c0e81fe3072fcd668177eecb4daab72321484), app version 2.3.0.

2. **The user closes the app using the App Switcher.**

    1. When this happens, we can’t stop the BackgroundSerivce from dying, based on these sources:

        1 . "A service runs in the main thread of its hosting process; the service does not create its own thread and does not run in a separate process unless you specify otherwise." source: https://developer.android.com/guide/components/services

        2. https://stackoverflow.com/a/39313881

        3. https://fabcirablog.weebly.com/blog/creating-a-never-ending-background-service-in-android

    2. When the app gets killed, we make it restart.  Were we already doing that?

3. **The operating system kills the app.**  To solve this, we’ve:

    1. Started the app with the `START_STICKY` flag, which tells the operating system to try to restart the app if it has killed it [(documentation link)](https://developer.android.com/reference/android/app/Service#start_sticky).  We did this in [commit ebe91f5](https://github.com/onnela-lab/beiwe-android/commit/ebe91f5d30c104e449c145b37a8a5195f1d184a6), app version 2.3.3.

    2. Considered making the app a Foreground Process, but decided not to, because that would involve an extra notification appearing.  Actually, can we make the app a Foreground Process? https://developer.android.com/guide/components/activities/process-lifecycle



## Data upload: do files ever fail to upload and get stuck on the phone?

During our testing, we did not observe any files get stuck on the phone and fail to upload to the server.  However, we did find and fix several code problems that could theoretically have caused this to happen:

1. **When the phone joins a WiFi network, we made it immediately start uploading files:** previously, the Android app only uploaded data files when a repeating timer told it to do so.  This could theoretically result in files getting stuck on the phone if the repeating timer was set to a low frequency and the phone wasn’t connected to WiFi very much.  We supplemented the repeating timer by adding a listener so that when the app connects to a WiFi network, it should immediately try to upload data files.  This should make file upload more reliable.

2. **Synchronized the file upload function:** while examining the code, we realized that the function that uploads data files can be called multiple times simultaneously.  This would be likelier to happen if the file upload frequency was set to a time shorter than one hour.  We don’t know what could have gone wrong if the file upload function tried to upload the same file twice, although it probably wouldn’t have resulted in any data being overwritten.  Nevertheless, we thought it safest to add Java’s `synchronize` keyword to the file upload function, which will prevent the function from being called more than once at a time.  Now, if the function is called twice, the first run must complete before the second run can start.

3. **Redid file upload timeout logic:** the file upload function has a built-in timeout to keep it from running for too long.  Previously, this timeout was set to be the file upload frequency (which is customizable for each study) minus 2.5 seconds, the idea being to prevent one call of the file upload function from overlapping with the next call.  However, if the file upload frequency was set to something very low, like 10 seconds, that would mean that each file upload function would time out after 7.5 seconds.  If a large file took more than 7.5 seconds to upload, it would never actually be uploaded to the server, and it would remain stuck on the phone.  After adding the Java `synchronize` keyword to the file upload function, we no longer needed to prevent the file upload function from being called while it was still running, since even if it’s called, it shouldn’t actually start until the previous call has finished.  Therefore, we hardcoded the file upload timeout to one hour, which should be long enough for the largest data files on the slowest WiFi connections.  We also added functionality to log errors in both Sentry and the Android App Log file if the app ever does hit the upload timeout.

All three of these fixes are in commit [971312b](https://github.com/onnela-lab/beiwe-android/commit/971312bbdbb04c4fc822aefae508457f403bab37), released with version 2.3.3 of the Android app.


## Other issues we fixed
We fixed several other bugs that may have either been crashing the BackgroundService or preventing the app from writing one type of data or another:

1. A permissions issue that sometimes crashed the app when trying to record the WiFi log: https://github.com/onnela-lab/beiwe-android/issues/34

