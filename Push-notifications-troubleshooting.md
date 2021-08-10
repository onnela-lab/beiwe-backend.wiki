_This page is a work in progress.  Please add to it if you come up with new helpful info._

If push notifications aren't working, here are things to check:

### Is Celery running?
[Celery](https://docs.celeryproject.org/en/stable/) is the task queue that Beiwe uses for sending push notifications, processing/batching data, and running Forest.  On a scalable deployment, Celery runs on the "data processing" aka "worker" server.

If Celery isn't running, one symptom is that `ArchivedEvent`s aren't being created.

To check if Celery is running, SSH into the worker server, and run `htop`.  If Celery is running, you should see something like this in the htop console:
```
|- /usr/bin/python /usr/bin/supervisord
|  |- python3 -m celery -A services.celery_push_notification...
|  |- python3 -m celery -A services.celery_data_processing w...
|  |  |- python3 -m celery -A services.celery_data_processin...
|  |  |- python3 -m celery -A services.celery_data_processin...
|  |- python3 -m celery -A services.celery_forest worker -Q ...
|     |- python3 -m celery -A services.celery_forest worker ...
|     |- python3 -m celery -A services.celery_forest worker ...
```

### Other possibilities

If you don't see that, then `supervisord` may not be running.  Start it by running `processing-start`.

* Does your participant have a current FCM token?  (Check using the database shell)

* Did an `ArchivedEvent` get created?  When a push notification fails to send, it often creates an `ArchivedEvent` in the database with a `status` message that gives some information.

* If your events are failing with the error message `google.auth.exceptions.RefreshError: ('invalid_grant: Invalid JWT Signature.', '{"error":"invalid_grant","error_description":"Invalid JWT Signature."}')`, your backend Firebase credentials key is probably invalid.  Go to the IAM & Admin console.  (To get there from the Firebase Console, click the Gear Icon -> Project Settings -> Service Accounts -> _n_ service accounts [under "All service accounts"]).  Once you're in the IAM & Admin console, click "Service Accounts" and then "Manage Keys" on the relevant Service Account.

