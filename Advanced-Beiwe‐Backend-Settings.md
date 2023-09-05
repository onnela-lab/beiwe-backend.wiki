The Beiwe-Backend contains some advanced settings that can be set by changing the values of various environment variables. There are two places to make these changes, one will apply to your data-processing servers, the other to your web-facing Elastic Beanstalk servers.

## Elastic Beanstalk
1. Log in to the [AWS Console](https://signin.aws.amazon.com/console), navigate to the Elastic Beanstalk console in the appropriate region. It will look similar to this:
> <img src="https://github.com/onnela-lab/beiwe-backend/assets/1715982/4d9a85a8-d2fb-49f9-a183-ebe6372af6a8" width="75%" height="75%">


2. Click on the appropriate Elastic Beanstalk Environment to bring you to its main console page. On the left-hand side click on configuration. 
> <img src="https://github.com/onnela-lab/beiwe-backend/assets/1715982/47978441-f18a-4698-97b0-01b85c75b795" width="20%" height="20%">

3. Scroll to the Environment Properties section.  You will see various variables that should be familiar from your deployment environment setup. Configuring advanced settings means making additions or changes to these values.


## Data Processing Servers
Setting environment variables for your data processing server(s) is accomplished by editing a somewhat weirdly-named file `remote_db_env.py`.

On the computer from which you ran the deployment operation there will be a file inside the beiwe-backend repository clone that you made. It will be here, where "staging5" is the name you gave your cluster: `cluster_management/environment_configuration/staging5_remote_db_env.py`

This file is generated as part of deployment logic, it will look like this, but in an apparently random order:
```
import os
os.environ['BEIWE_SERVER_AWS_ACCESS_KEY_ID'] = 'never_share'
os.environ['BEIWE_SERVER_AWS_SECRET_ACCESS_KEY'] = 'absolutely_do_not_share_this_one_anywhere'
os.environ['DOMAIN_NAME'] = 'your.beiwe.domain.name.biz'
os.environ['FLASK_SECRET_KEY'] = 'totally_secure_random_string'
os.environ['S3_BUCKET'] = 'probably_your_environment_name_plus_36_digits_of_junk'
os.environ['SENTRY_DATA_PROCESSING_DSN'] = 'https =//some_base64_junk@sentry.io/a_number'
os.environ['SENTRY_ELASTIC_BEANSTALK_DSN'] = 'https =//some_base64_junk@sentry.io/a_number'
os.environ['SENTRY_JAVASCRIPT_DSN'] = 'https =//some_base64_junk@sentry.io/a_number'
os.environ['SYSADMIN_EMAILS'] = 'your_email@emailz.biz'
os.environ['RDS_DB_NAME'] = 'this_is_your_database_server_name'
os.environ['RDS_HOSTNAME'] = 'the_url_to_your_database'
os.environ['RDS_PASSWORD'] = 'dont_share_ever'
os.environ['RDS_USERNAME'] = 'nor_this_one'
```

This is a Python file that injects environment variables into the environment, it is run very early during the beiwe-backend loading process. To add a value simply copy that `os.environ['key_name'] = 'key_value'` syntax.

You can either edit this file on your computer and deploy a new data processing server, or you can ssh onto your existing data processing server and edit the same file located at `/home/ubuntu/beiwe-backend/config/remote_db_env.py`. If you do this you will need to run the `processing-restart` command to restart the beiwe-backend code running on that server.

***

## Advanced Setting Documentation

The advanced settings are documented in the settigns.py file in the config folder of the beiwe-backend repository, [this is a direct link to the most up-to-date version of that file](https://github.com/onnela-lab/beiwe-backend/blob/main/config/settings.py). This file is likely more up-to-date than this page, but is intended for developers. If you believe that there is a lack of clarity or this page needs to be updated please [create an issue referencing this page](https://github.com/onnela-lab/beiwe-backend/issues).



### S3_REGION_NAME
S3 has an odd history, as far as we know it was originally only in us-east-1, and we encountered some issues with deployments in other regions. This value needs to be a valid AWS short-name.

This setting affects both Elastic Beanstalk and Data Processing servers.

Defaults to "us-east-1"

### DOWNLOADABLE_APK_URL
The url for the Android that the download link on the bottom-right corner of most Beiwe webpages points to.
By default this points to a version of the beiwe app that enables the call data logging feature (which is
disallowed on the Play Store version of the app), and allows entry of a custom URL for the server at user
registration time. If you want to host your own custom build of the beiwe app override this value.

This setting only affects Elastic Beanstalk servers.

Default value is "https://beiwe-app-backups.s3.amazonaws.com/release/Beiwe-LATEST-commStatsCustomUrl.apk"


### CONCURRENT_NETWORK_OPS

Modifies the number of concurrent network operations that the server will use with respect to
accessing multiple files on S3. This is a particularly advanced technical detail and should only be changed
by an administrator/developer who understands both the Python GIL and the multithreading paradigm in use
by the beiwe-backend, and who is looking to optimize performance. Values probably should differ for
data processing (which have high cpu load when accessing s3) vs frontend servers (which have a very
weird and frankly-buggy relationship with accessing s3 during data download).

Default value is the number of cpu cores times 2.

### FILE_PROCESS_PAGE_SIZE
This sets the number of files to be pulled in and processed simultaneously on data processing servers,
it has no effect on frontend servers. This affects the ram utilization of file processing.
A larger "page" of files to process is more efficient with respect to network bandwidth (and
therefore S3 costs), but will use more memory. Individual file size ranges from bytes to tens of
megabytes, so memory usage can be spikey and difficult to predict. Expects an integer number.

This setting only affects Data Processing servers.

The default value is 100.


## Push Notification settings

### PUSH_NOTIFICATION_ATTEMPT_COUNT
The number of attempts when sending push notifications to unreachable devices after which the server should give up.
Push notification send attempts run every 6 minutes, a value of 720 is 3 days. (24h * 3days * 10 attempts per hour = 720)
Only affects data processing servers, expects an integer value. (May be deprecated without warning.)

This setting only affects Data Processing servers.

The default value is 720 days.

### BLOCK_QUOTA_EXCEEDED_ERROR
There is a possible error inside the push notifications logic that can result in spam on Sentry error reports,
this setting disables that "QuotaExceededError". (Note that under the conditions where you need to enable this flag, those events will
still cause push notification failures, which interacts with PUSH_NOTIFICATION_ATTEMPT_COUNT, so you may want to raise that value.)

This setting only affects Data Processing servers.

Set to "true" to block errors, defaults to false.


## Global User Permissions Settings

### REQUIRE_SITE_ADMIN_MFA
This setting forces all **Site Admin** users to enable MFA on their accounts.  Site Admins already have a hardcoded **20**
character password requirement, but organizations may have policies requiring for MFA for platforms with PII, or other legal reasons related to sensitive data.

This setting only affects Elastic Beanstalk servers.

Set to "true" to enable, defaults to false.

### DATA_DELETION_USERTYPE
This setting sets the user types that are alllowed to initiate the data deletion operation for a study participant.

This setting only affects Elastic Beanstalk servers.

Valid values are "study_admin", "study_researcher", and "site_admin". Defaults to study_researcher.



## Developer (or staging server) Settings

### STORE_DECRYPTION_LINE_ERRORS

Developer debugging settings for working on decryption issues, which are particularly difficult to
manage and may require storing [substantially] more data than there is in a Sentry error report.
NEVER ENABLE THIS ON PRODUCTION ENVIRONMENTS, IT MAY CAUSE PRIVATE DATA LEAKAGE.

This setting only affects Elastic Beanstalk servers.

Set to "true" to enable, defaults to false.


# UPLOAD_LOGGING_ENABLED
This setting only affects Elastic Beanstalk servers, it enables ~verbose logging of data upload and is intended for debugging.

Set to "true" to enable, defaults to false.