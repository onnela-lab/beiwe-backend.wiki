If push notifications aren't working, here are things to check:

* Is Celery running?

* Did an `ArchivedEvent` get created?  When a push notification fails to send, it often creates an `ArchivedEvent` in the database with a `status` message that gives some information.

* If your events are failing with the error message `google.auth.exceptions.RefreshError: ('invalid_grant: Invalid JWT Signature.', '{"error":"invalid_grant","error_description":"Invalid JWT Signature."}')`, your backend Firebase credentials key is probably invalid.  Go to the IAM & Admin console.  (To get there from the Firebase Console, click the Gear Icon -> Project Settings -> Service Accounts -> _n_ service accounts [under "All service accounts"]).  Once you're in the IAM & Admin console, click "Service Accounts" and then "Manage Keys" on the relevant Service Account.

