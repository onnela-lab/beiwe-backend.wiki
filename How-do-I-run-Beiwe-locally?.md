#### Before anything else you should read through the virtual environment notes in the deployment guide.  You should create a virtual environment for running the Beiwe codebase and get comfortable with them.  This is essentially a guide to setup for Beiwe development, so I recommend thoroughly recommend using `pyenv` and `pyenv-virtualenv` for managing various versions of python and their respective virtual environments.

## The answer is complex

Due to fundamental security/privacy needs of Beiwe it is absolutely necessary to have a server with a url (not an IP address) and an SSL certificate to receive uploaded and downloaded data.  Beiwe transmits and receives Personally Identifiable Information as well as medical or otherwise private and/or protected communications.

The legal and financial risks\* of supporting any plaintext data transmission mode for Beiwe are so overwhelmingly harsh that it is simply not worth it.  Because of this the _Android and the iOS\*\* Apps_ will only connect to Beiwe servers with SSL certificates.

\*I can only speak to legalities in the United States.
\*\*I need to check this for iOS, but I'm pretty sure it is correct.

## However

There are services you can use to bridge the SSL issue development puposes.  We have had success with [ngrok](https://ngrok.com/) to create endpoints that are then received on the local environment.


## What _can_ I run locally?

Quite a bit, you just have to provide useful credentials.

There are some actions (most notably study participant creation, data upload, and data download) that require access to S3, so you will need to ensure your AWS credentials are present and have read/write access to your S3 bucket.

### If you have a live deployment you can use those credentials to create _full system access_

If you have an Elastic Beanstalk cluster you can pull credentials from the configuration tab of the AWS Online Console.  If you are SSHing onto a data processing server or AMI instance there will be a file in `/home/ubuntu/beiwe-backend/config/remote_db_env.py` that you can copy.

All you have to do is set these values as environment variables before running the Beiwe backend, or stick them in a properly formatted remote_db_env.py file and stick it in `config/remote_db_env.py`.

If you are connecting to a remote database you may have to ensure that you have configured network access from external sources.

### If you just want to run a fully local instance
The process is fairly simple.  (You will need to set up your python environment first.)

I recommend you create a file that defines the Beiwe environment variables, and then source it before running the local server or ipython shell.  Create a folder named `private` in the root of the repo and create a file named something like `env.sh`.  Files in this folder will be ignored by git.  When you want to run the backend locally you will need to run 

### OK, and what about setting up a local database?
Beiwe automatically determines that it is running without a remote database.  By default it creates a sqlite database in the `private` folder, no other steps are necessary.  You will still need to run `python manage.py migrate` to set up the database schema.

### Alright, its all set up, now what?
To run your local codebase run `source private/env.sh` and then `python app.py` from the project root.

When you run `python app.py` beiwe checks for any missing required variables and tells you if anything is missing.

To get the python shell for Beiwe source your env file and run `python manage.py shell_plus` from the project root.

To executy data processing I recommend loading a shell and manually entering the following (this is in place of configuring Celery, as is done on live server deployments):
```
python manage.py shell_plus
In [1]: from libs.file_processing import process_file_chunks
In [2]: process_file_chunks()
```