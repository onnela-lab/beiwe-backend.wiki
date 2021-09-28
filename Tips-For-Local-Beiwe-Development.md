#### Before anything else...
Please read through the virtual environment notes in the deployment guide.  You should create a virtual environment for running the Beiwe codebase, and generally it is a requirement of Python software development that you get comfortable with them.

Beiwe is a living project with a _live server component_.  Consequently, it periodically requires updates to the underlying version of Python.  My recommendation is to use `pyenv` and `pyenv-virtualenv` for managing various versions of python and their respective virtual environments.  There is a convenient install that command that you can find [here](https://github.com/pyenv/pyenv-installer), you can find the project's repo [here](https://github.com/pyenv/pyenv), you can find the list of system dependencies required to compile Python [here](https://github.com/pyenv/pyenv/wiki#suggested-build-environment), and the common build issue help page [here](https://github.com/pyenv/pyenv/wiki/Common-build-problems).

## The answer is complex

Due to fundamental security/privacy needs of Beiwe it is absolutely necessary to have a server with a url (not an IP address) and an SSL certificate to receive uploaded and downloaded data.  Beiwe transmits and receives Personally Identifiable Information as well as potential medical or otherwise private and/or protected communications.

The legal and financial risks\* of supporting any plaintext data transmission mode for Beiwe are so overwhelmingly harsh that it is simply not worth it.  Because of this the _Android and the iOS\*\* Apps_ will only connect to Beiwe servers with SSL certificates.

\*I can only speak to legalities in the United States.
\*\*I need to check this for iOS, but I'm pretty sure it is correct.

## However

There are services you can use to bridge the SSL issue development purposes.  We have had success with [ngrok](https://ngrok.com/) to create endpoints that are then received on the local environment.


## What _can_ I run locally?

Quite a bit, you just have to provide useful credentials.

There are some actions (most notably study participant creation, data upload, and data download) that require access to S3, so you will need to ensure your AWS credentials are present and have read/write access to your S3 bucket.

### If you have a live deployment you can use those credentials to create _full system access_

If you have an Elastic Beanstalk cluster you can pull credentials from the configuration tab of the AWS Online Console.  If you are SSHing onto a data processing server or AMI instance there will be a file in `/home/ubuntu/beiwe-backend/config/remote_db_env.py` that you can copy.

All you have to do is set these values as environment variables before running the Beiwe backend, or stick them in a properly formatted remote_db_env.py file and stick it in `config/remote_db_env.py`.

If you are connecting to a remote database you may have to ensure that you have configured network access from external sources.

### If you just want to run a fully local instance
The process is fairly simple.  (You will need to set up your python environment first.)

I recommend you create a file that defines the Beiwe environment variables, and then `source` it before running the local server or ipython shell (accessible with `python manage.py shell_plus`).  The repo is pre-configured to ignore everything in a folder named `private` in the root of the repo, so go ahead at and create a file named something like `env.sh`.  Files in this folder will be ignored by git.


### OK, and what about setting up a local database?
The Beiwe Backend automatically determines that it is running locally (see advanced info below for more) and assumes that you are running a local configuration.  By default it creates a sqlite database in the `private` folder, and no other steps are necessary.  You will still need to run `python manage.py migrate` to set up the database schema.


### Alright, its all set up, now what?
To run your local codebase run `source private/env.sh` and then `python app.py` from the project root.

When you run `python app.py` Beiwe checks for any missing required variables and tells you if anything is missing.

To get the python shell for Beiwe source your env file and run `python manage.py shell_plus` from the project root.

To execute data processing I recommend loading a shell and manually entering the following (this is in place of configuring Celery, as is done on live server deployments):
```
python manage.py shell_plus
In [1]: from libs.file_processing import process_file_chunks
In [2]: process_file_chunks()
```

### Advanced Mode A.K.A. "I'm impatient" A.K.A. "I want to run postgres"
In order to enable and use a postgres database you can mimic the same configuration file that is automatically read in by the codebase on the data processing server.  Create a file named `remote_db_env.py` in the config folder and populate your variables like this:
```
import os
os.environ['DOMAIN_NAME'] = "localhost"
os.environ['FLASK_SECRET_KEY'] = "abcdefg..."
os.environ['S3_BUCKET'] = "something"
os.environ['SYSADMIN_EMAILS'] = "an_name@localhost"
os.environ['BEIWE_SERVER_AWS_ACCESS_KEY_ID'] = "xxxxxx"
os.environ['BEIWE_SERVER_AWS_SECRET_ACCESS_KEY'] = "yyyyyy"
os.environ['S3_BUCKET'] = "a_bucket_name"
os.environ['S3_REGION_NAME'] = "us-east-1"  # probably irrelevant.

# RDS is the AWS database service, these variables directly translate to postgres parameters
os.environ["RDS_DB_NAME"] = 'a_databas_name'
os.environ["RDS_HOSTNAME"] = "localhost"
os.environ["RDS_PASSWORD"] = "a_password"
os.environ["RDS_USERNAME"] = 'a_username'
```

The above code fills environment variables for the Python runtime and the presence of the remote_db_env.py file in your codebase informs Django that it should look for a postgres database instead of the sqlite database.