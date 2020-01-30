_**Note: if you're looking for instructions on how to update a Beiwe cluster from Python 2.7 to 3.6, read the page [Upgrading from Python 2 to 3](https://github.com/onnela-lab/beiwe-backend/wiki/Upgrading-from-Python-2-to-3).**_

# Beiwe AWS setup and deployment instructions

There are two ways to set up Beiwe: [the easy way (single-server Amazon Machine Image, or "AMI")](https://github.com/onnela-lab/beiwe-backend/wiki/Deployment-instructions/#quick-setup-single-server-ami), and the [robust, scalable way (setting up a server cluster)](https://github.com/onnela-lab/beiwe-backend/wiki/Deployment-instructions/#robust-scalable-setup-configuring-a-server-cluster).

# Quick setup (single-server AMI)
**The AMIs Below are configured for the legacy Python 2 version of the Beiwe Backend.  Updating to the newer Python 3 codebase is non-trivial and untested.  There is an open issue (#119) for this.**

*This sets up a Beiwe deployment on a single Amazon EC2 server.  The setup process is comparatively simple, but the deployment doesn't scale well and may not run reliably for an extended time without maintenance.  This is a good way to evaluate the Beiwe platform, but if you're using a single-server Beiwe deployment, we don't recommend supporting more than 20 total study participants or running the server for more than a month.  For a more robust and scalable deployment, see the more involved option: [setting up a Beiwe server cluster](https://github.com/onnela-lab/beiwe-backend/wiki/Deployment-instructions/#robust-scalable-setup-configuring-a-server-cluster).*

| AMI ID | Region |
| --- | --- |
| [Beiwe_v0.2 (ami-d97ddea6)](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#launchAmi=ami-d97ddea6) | us-east-1 (Virginia) |
| [Beiwe_v0.2_Europe (ami-2b606452)](https://console.aws.amazon.com/ec2/v2/home?region=eu-west-1#launchAmi=ami-2b606452) | eu-west-1 (Ireland) |
| [Beiwe_v0.2_Australia (ami-8d4f9def)](https://console.aws.amazon.com/ec2/v2/home?region=ap-southeast-2#launchAmi=ami-8d4f9def) | ap-southeast-2 (Sydney) |

### Launch your server from the public Beiwe AMI

1. **Log in to your Amazon Web Services account, or create one** by going to https://aws.amazon.com and clicking "Create an AWS account".

2. **Launch the most recent Beiwe AMI** by clicking one of the AMI links above.  This will take you through a series of screens to launch an AWS EC2 server in an Amazon data center in Virginia or Ireland:

    1. This should take you to a screen in the AWS web console titled "Step 2: Choose an Instance Type".  Deploypments handling live studies will experience the most consistent performance on C5/C5a and M5/M5a servers, low-load deployments can use T3-series servers. A `C5.large` is able to handle quite a lot of traffic, and should cost about $62/month according to [ec2instances.info](https://ec2instances.info/?region=us-east-1&cost_duration=monthly).  If you require anything greater than this consider using a cluster deployment.

    2. On step 3, "Configure Instance Details", set "Auto-assign Public IP" to "Enable".

    3. On steps 4 and 5 ("Add Storage" and "Add Tags"), you don't need to make any changes from the defaults, but you can if you wish.

    4. On step 6, "Configure Security Group", add two rules: allow HTTP from all IP addresses, and allow HTTPS from all IP addresses.

    5. Launch your instance- this will take a few minutes.

3. **At this point, you should be able to see and log in to the web interface on your new Beiwe server.**  In the AWS web console, go to [the table of EC2 instances in the `us-east-1` region](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Instances:sort=instanceId), find the instance you just started, and copy the IPv4 Public IP- this is your server's IP address.  Enter that IP address into your browser's address bar, and you should see a login page.  You can log in with the username `default_admin` and password `abc123`.  You can test all the features in the Beiwe web interface, but it's not secure yet, you can't create study participants, study participants can't upload data, and you can't download data.  To fix those issues, follow the next steps.

### Configure security and data storage on your server

1. **SSH into your instance** from your local computer, using the key you selected during the launch process.  You should store the key somewhere on your computer; on Linux and Mac OS, a good default location is the `~/.ssh` directory.  On Linux, you'll also need to `chmod 600` the key file.  Once you've done that, SSH into your instance like this:
    ```
    $ ssh ubuntu@[Your server's IPv4 address] -i [Filepath of your SSH key]
    ```

2. **Replace Flask's secret key with a random string**.  On the server, run this command:
    ```
    $ sed -i -r 's/replace_with_random_string/'$(cat /dev/random | tr -dc \"a-zA-Z0-9\" | fold -w 32 | head -n 1)'/g' ~/beiwe-backend/config/remote_db_env.py
    ```
    Then reload the Flask app:
    ```
    $ touch $HOME/beiwe-backend/wsgi.py
    ```

3. **Point your domain name to this server**.  (This is a prerequisite for adding an SSL certificate).  In your DNS provider, point an A record to the IPv4 address (labeled "IPv4 Public IP" in the AWS web console's EC2 instances table), or point a CNAME record to the address labeled "Public DNS (IPv4)" in the EC2 instances table.

    * Once you've set up a domain name, open the Apache config file.  Here's how to edit it with nano, a command-line text editor:
        ```
        $ sudo nano /etc/apache2/sites-enabled/000-default.conf
        ```
        In the Apache config file, find the line beginning with `ServerName`, and replace `beiwe.org` with your domain name.  Then restart Apache from the command line like this:
        ```
        $ sudo service apache2 restart
        ```

4. **Add an SSL Certificate**.  We recommend using Certbot [(follow the documentation here)](https://certbot.eff.org/#ubuntuxenial-apache).

5. **Reset the password** for the user with username `admin`.  Once you've logged in on your server's web interface, click "Manage Credentials" in the top navigation bar, and reset your password to something secure.

6. **Attach an S3 bucket**:

    1. Create an S3 bucket in the AWS web console.

    2. Also in the AWS web console, create an IAM user with "Programmatic access" and with this policy attached (but replace "`[Your S3 bucket name]`" with the name of your S3 bucket):
        ```
        {
            "Version": "2012-10-17",
            "Statement": [
                {
                    "Effect": "Allow",
                    "Action": "s3:*",
                    "Resource": "arn:aws:s3:::[Your S3 bucket name]*"
                }
            ]
        }
        ```

    3. On your server, in the file `~/beiwe-backend/config/remote_db_env.py`, update these three values:
        ```
        os.environ['S3_BUCKET'] = ''                   # Replace with your S3 bucket's name
        os.environ['S3_ACCESS_CREDENTIALS_KEY'] = ''   # Replace with your IAM user's Secret Key
        os.environ['S3_ACCESS_CREDENTIALS_USER'] = ''  # Replace with your IAM user's Access Key
        ```

    4. Run `$ sudo service apache2 restart`

7. **Remove any SSH keys you don't recognize** from the file `~/.ssh/authorized_keys` (there may be an authorized SSH key left in that file as part of the AMI generation process).  But don't delete the key you *do* use to SSH into your server, or you won't be able to get back in!

8. **Create a study** on your new server, and test it by downloading the [Beiwe2 Android app from Google Play](https://play.google.com/store/apps/details?id=org.beiwe.app) or the [Beiwe2 iOS app from the App Store](https://itunes.apple.com/us/app/beiwe2/id1312962738?mt=8) and registering as a participant.  The Beiwe2 app allows you to specify a custom domain name during registration/enrollment; the Beiwe app at [studies.beiwe.org/download](studies.beiwe.org/download) doesn't allow you to use a custom domain (it only connects to [studies.beiwe.org](studies.beiwe.org).

### Updating your single-server deployment

After you've set up your deployment, you need to update it with new commits from GitHub.  To do this:

1. **Update the code**: SSH into your server, `cd` into `$HOME/beiwe-backend`, and run `$ git pull`.

2. **Update requirements**: Run `$ pip install -r requirements.txt`.  If that fails, try it again with `sudo`.

3. **Update environment variables**: Now that you've updated the code, check if there are any new variables defined in `config/remote_db_env.py.dummy` that aren't defined in `config/remote_db_env.py`, and if there are any, copy them to `config/remote_db_env.py`, and define them if necessary.

4. **Update cron**: Look at the file `services/ami_cron_target.py`, which has several predefined frequencies: `FIVE_MINUTES` (intended to be run every 5 minutes), `HOURLY`, `FOUR_HOURLY`, `DAILY`, AND `WEEKLY`.  Some predefined frequencies have lists of tasks to run; others are blank.

    Now edit the crontab file with the command `$ crontab -e`.  Don't use `sudo`, because you want to edit the crontab file for the `ubuntu` user, *not* for the `root` user.  If `services/ami_cron_target.py` has any predefined frequencies with tasks to run, make sure those frequencies are also scheduled in the crontab file.  If they aren't in the crontab file, add them at the appropriate schedules.

5. **Update the database schema** by running `$ python3 manage.py migrate`.

6. **Restart Apache**: `$ sudo service apache2 restart`.


***

# Robust, scalable setup (configuring a server cluster)
*These instructions assume that you have a local computer running Linux, MacOS, or Windows Subsystem for Linux.*

### Create an Amazon Web Services (AWS) account
1. If you don't have an Amazon Web Services account, go to https://aws.amazon.com and click "Create an AWS account".
2. Choose an AWS region that offers the services you need (comparison table: https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/) and is relatively close to the patients in your studies.

### Obtain a domain name
*You'll need to run your Beiwe deployment at a domain name; you can either buy one (like example.com) or obtain one from your organization (e.g., beiwe.myresearchcenter.myuniversity.edu).*

### Set up an IAM user with sufficient permissions
*Before you can do anything in the AWS Command-Line Interface (CLI), you need to use the AWS web interface to create an Identity and Access Management (IAM) user with the `AdministratorAccess` policy attached.  Here's how to do that:*
1. Log in to the AWS web GUI (https://signin.aws.amazon.com/console), and go to "Services" > "Security, Identity, & Compliance" > "IAM"
2. On the left sidebar, click "Users" and then the "Add User" button.  Fill in "User name" with a value of your choice, select "Programmatic access", and click "Next".  On the next screen, select "Attach existing policies directly", and check the box next to `AdministratorAccess`.  Click "Next", then review, and click "Create User".
3. Download or copy the generated credentials ("User", "Access key ID", and "Secret access key") and save them; you will need them in a later step!

### Generate a deployment key
*You need a deployment key so that you can SSH from your local machine into the AWS servers you're setting up.  Here's how to generate one:*
1. Go to "Services" > "Compute" > "EC2".  Then in the left sidebar, under "Network & Security", click "Key Pairs".
3. Click the "Create Key Pair" button, give it a name of your choice, and click "Create".  Your browser should automatically download the private key as a .PEM file.
4. Store the private key in an appropriate location on your local computer; on a Linux or MacOS machine, a good default location is the `~/.ssh/` directory.
5. If you're on Linux, `chmod 600` the private key.

### Create a Sentry account
*Beiwe needs to be linked to a Sentry.io account to monitor errors and stack traces.*
1. Create an account on [Sentry.io](https://sentry.io/).  You can use the free tier; the primary limitation of that tier is that it only lets you create one login account.
2. Create a project
3. Once you have created or selected a project, click "Project Settings" in the top right corner, then in the left side menu, under "Data", click "Client Keys (DSN)".
4. Save the "DSN" and "DSN (Public)" values- you'll need them in a later step.

### Configure your application
1. `git clone` the `beiwe-backend` repository to your local computer.  `git checkout` the `master` branch, and navigate to the `cluster-management/general_configuration` directory.
2. Make sure you are using Python 3.6 inside the `beiwe-backend` directory.  If you have a different version of Python installed on your computer you can try out [pyenv](https://github.com/pyenv/pyenv) to build python 3.6.  Note that depending on your operating system you may need to try the `python3` executable, and possibly use `pip3` command for installing software.  Note also that system versions of python are subject to change between os releases.  Beiwe should be compatible with all python versions more recent than 3.6.
3. Copy the file `aws_credentials.example.json` to create a new file called `aws_credentials.json`.  Open the new file `aws_credentials.json` and fill in the appropriate values:
    * `AWS_ACCESS_KEY_ID` is the "Access key ID" from the IAM user you created in the step above.
    * `AWS_SECRET_ACCESS_KEY` is the "Secret access key" from the IAM user you created in the step above.
4. Copy the file `global_configuration.example.json` to create a new file called `global_configuration.json`.  Open the new `global_configuration.json` file and fill in the appropriate values:
    * `DEPLOYMENT_KEY_NAME` is the name of the deployment key you generated above (don't include the ".pem" filename extension).
    * `DEPLOYMENT_KEY_FILE_PATH` is the absolute filepath (including the filename and ".pem" extension) for where the deployment key is stored on your local computer.
    * `VPC_ID`: when you select an AWS region, AWS automatically creates one Virtual Private Cloud (VPC) for you.  To find its ID, go to "Services" > "Networking & Content Delivery" > "VPC".  Under "Resources", you should see a link for "1 VPC" (or a higher number, if you have manually created additional VPCs); click on that link, and then get your VPC ID from the table; it should be formatted like `vpc-6789abcd`.
    * `AWS_REGION` is Amazon's lowercase, hyphenated name for the region you're using.  For example, if your region is "US East (Ohio)", this value should be `us-east-2`; if your region is "Asia Pacific (Sydney)", this value should be `ap-southeast-2`.  You can look up the lowercase, hyphenated names here: http://docs.aws.amazon.com/general/latest/gr/rande.html#elasticbeanstalk_region
    * `SYSTEM_ADMINISTRATOR_EMAIL` is the email address that AWS will send error messages, alarm notifications, and other alert emails to.  This can be whatever you choose, but it should be an email address that the engineer running the Beiwe deployment checks regularly.
5. Make sure you have `pip`, the Python package manager (https://pip.pypa.io/en/stable/), installed on your local computer.  (Again, depending on your operating system version, you may need to use `pip3`)  Then, in your local copy of the `beiwe-backend` repo, `cd` into the `cluster_management/` directory and run:
    ```
    $ pip install -r launch_requirements.txt
    ```
6. Still in the `cluster_management/` directory, run:
    ```
    $ python launch_script.py -help-setup-new-environment
    ```
    Give a name for your environment when prompted to do so; from here on, we'll refer to that name you provided as `[YOUR-ENV-NAME]`.  The script will then automatically create two more configuration files in `cluster_management/environment_configuration`.
7. In the directory `cluster_management/environment_configuration`, edit both files:
    * In the file `[YOUR-ENV-NAME]_beiwe_environment_variables.json`:
        * `SENTRY_JAVASCRIPT_DSN`: this should be a `DSN (Public)` value from your Sentry.io account.
        * `SENTRY_ANDROID_DSN`, `SENTRY_ELASTIC_BEANSTALK_DSN`, `SENTRY_DATA_PROCESSING_DSN`: these should all be non-public DSN values from your Sentry.io account.  A DSN identifies which Sentry project errors get submitted to.  If you want Android errors, Elastic Beanstalk errors, and Data Processing errors all lumped together in the same project, you can provide the same DSN for each of those.  If you want the errors grouped in different projects, you can give each one a DSN for a different Sentry project.
        * `DOMAIN`: this is your server's domain name, including subdomains.  (Don't include the http:// or https:// prefix.)
    * The file `[YOUR-ENV-NAME]_server_settings.json` contains default server types for your Beiwe deployment.  You don't *need* to edit this in any way, but you are welcome to do so.

8. `cd` back into `cluster_management/` and enter the commands below.  Each command will prompt you to `Enter the name of the Elastic Beanstalk Environment you want to run this operation on`; provide it with exactly the same environment name you used in the previous step.
    ```
    $ python launch_script.py -create-environment
    $ python launch_script.py -create-manager
    $ python launch_script.py -create-worker # (only necessary for larger clusters, or if you are using many small servers.)
    ```
    All three of these commands take several minutes to run, because they all involve waiting for AWS to spin up servers.  For more information about what each of these commands does, run:
    ```
    $ python launch_script.py --help
    ```
    If any of the above commands fail with error messages about "Instance Profiles" or other IAM entities, you may be in a situation where you've run parts of the setup multiple times and there are old AWS Instance Profiles hanging around that you need to delete.  You can delete all Instance Profiles by running `python launch_script.py -purge-instance-profiles`, but BE VERY CAREFUL using this command and DO NOT USE IT if you have a functional Elastic Beanstalk cluster, it will wipe everything and force you to restart your setup from scratch.

### Set up the AWS Elastic Beanstalk Command-Line Interface (EB CLI)
1. Install the EB CLI; follow the instructions on this page: [Install the Elastic Beanstalk Command Line Interface (EB CLI)](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install.html)
2. In the `beiwe-backend` repo, configure the file `.elasticbeanstalk/config.yml`:
    ```
    branch-defaults:
      master:                            # You can change "master" to any branch name
        environment: [YOUR-ENV-NAME]
    global:
      application_name: beiwe-application
      default_ec2_keyname: [DEPLOYMENT_KEY_NAME]  # Same as in global_configuration.json
      default_platform: 64bit Amazon Linux 2018.03 v2.9.4 running Python 3.6
      default_region: [AWS_REGION]                # Same as in global_configuration.json
      profile: eb-cli                             # this name just needs to match a profile declared in ~/.aws/
      sc: git
    ```
3. `cd` into the root directory of the `beiwe-backend` repo, and run
    ```
    $ eb init
    ```
    When asked to provide your credentials, use the same IAM user credentials you pasted into `cluster_management/general_configuration/aws_credentials.json`.  If it prompts you to add AWS CodeCommit, you can answer "`n`".
4. From the root directory of the `beiwe-backend` repo, run:
    ```
    $ eb deploy
    ```
    Any time you want to update your deployment to the current version of the code, you can just run:
    ```
    $ git pull
    $ eb deploy
    ```
    For more information on using Elastic Beanstalk with Git, read [Using the EB CLI with Git](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb3-cli-git.html).


### Configuring DNS
Beiwe doesn't run on a single server; it runs behind a Load Balancer that distributes incoming requests to multiple servers.  You need to point your domain name to the address of your deployment's Load Balancer.  Go to "Services" > "EC2" and click "Load Balancers" in the left column.  From the table of Load Balancers, copy the "DNS name" of your Load Balancer- this is the address you need to point your domain name at.

Note: a Load Balancer *doesn't* have an IP address; it only has a URL that's formatted like `awseb-AWSEBLoa-ABCDEF123456-1234567890.us-east-1.elb.amazonaws.com`.  Because of that:

* If you want to use a *root domain* like `example.com`, you may need to use Amazon Route 53 for your DNS.  DNS specifications require that the root domain have an A record attached, and most DNS providers will only allow an A record to point to an IP address (which a Load Balancer doesn't have), not a URL.  Route 53 is unusual in that it does allow you point an A record to a URL.  We've heard that some other DNS providers will let you point an A record to a URL, but we don't know which providers those are.

* If you want to use a *subdomain* like `beiwe.example.com`, you can use a DNS provider of your choice; you can use a CNAME record to point from your subdomain to the Load Balancer's URL.


### Configuring SSL
*Because Beiwe often deals with sensitive data covered under HIPAA, it's important to add an SSL certificate so that web traffic is encrypted with HTTPS.*

1. You can use your own SSL certificate, or one provided by your organization, or a free SSL certificate from Amazon Certificate Manager (ACM).  If using ACM, use the web interface to request an SSL certificate for your deployment ([see documentation here](http://docs.aws.amazon.com/acm/latest/userguide/gs-acm-request.html)).  Amazon Certificate Manager [will check that you control the domain by sending verification emails](http://docs.aws.amazon.com/acm/latest/userguide/gs-acm-validate.html) to the email addresses in the domain's WHOIS listing, so make sure you can receive emails from at least one of those addresses.

2. Once you have an SSL certificate attached to your domain, force all HTTP traffic to be redirected to HTTPS.  In the `beiwe-backend` repo, uncomment the last several lines of `.ebextensions/01.config` (it may already be uncommented in the repo as an SSL certificate is required for Beiwe to work):
    ```
    # uncomment this section to force SSL connections 
    files:
    "/etc/httpd/conf.d/ssl_rewrite.conf":
        mode: "000644"
        owner: root
        group: root
        content: |
            RewriteEngine On
            <If "-n '%{HTTP:X-Forwarded-Proto}' && %{HTTP:X-Forwarded-Proto} != 'https'">
            RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI} [R,L]
            </If>
    ```

3. To push the changes you've made in `.ebextensions/01.config`, run:
    ```
    $ eb deploy
    ```

### Configuring the Data Analysis Pipeline

Follow the instructions on this Wiki page: [Data Analysis Pipeline setup and update instructions](https://github.com/onnela-lab/beiwe-backend/wiki/Data-Analysis-Pipeline-setup-and-update-instructions).