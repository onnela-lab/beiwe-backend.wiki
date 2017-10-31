### Create an Amazon Web Services (AWS) account
1. Go to https://aws.amazon.com and click "Create an AWS account"
2. Choose an AWS region that offers the services you need (comparison table: https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/), is relatively close to the patients in your studies, and is relatively cheap.
3. You'll need to grab your "AWS Region" and your "VPC ID".

### Obtain a domain name
*You'll need to run your Beiwe deployment at a domain name; you can either buy one (like example.com) or obtain one from your organization (e.g., beiwe.myresearchcenter.myuniversity.edu).*

### Set up an IAM user with sufficient permissions
*Before you can do anything in the AWS Command-Line Interface (CLI), you need to use the AWS web interface to create an Identity and Access Management (IAM) user with the `AdministratorAccess` policy attached.  Here's how to do that:*
1. Log in to the AWS web GUI (https://signin.aws.amazon.com/console)
2. Go to "AWS services" > "All services" > "Security, Identity, & Compliance" > "IAM"
3. Click "Create individual IAM users" > "Manage Users"
4. Click "Add User"
5. Fill in "User name" with a value of your choice
6. Under "Access type", select "Programmatic access", and click "Next"
7. On the next screen, click "Attach existing policies directly", and check the box next to "AdministratorAccess"
8. Click "Next", then review, and click "Create User"
9. Download or copy the generated credentials ("User", "Access key ID", and "Secret access key") and save them; you will need them in a later step!

### Generate a deployment key
*You need a deployment key so that you can SSH from your local machine into the AWS servers you're setting up.  Here's how to generate one:*
1. Go to "AWS services" > "All services" > "Security, Identity, & Compliance" > "IAM"
2. In the left sidebar, under "Network & Security", click "Key Pairs"
3. Click the "Create Key Pair" button, give it a name of your choice, and click "Create".  Your browser should automatically download the private key as a .PEM file.
4. Store the private key in an appropriate location on your local computer; on a Linux or MacOS machine, a good default location is the `~/.ssh/` directory.
5. If you're on Linux, `chmod 600` the private key.


### Create a Sentry account
*Beiwe needs to be linked to a Sentry.io account to monitor errors and stack traces.*
1. Create an account on [Sentry.io](https://sentry.io/).  You can use the free tier; the primary limitation of that tier is that it only lets you create one login account.
2. Create a project
3. Once you have created or selected a project, click "Project Settings" in the top right corner, then in the left side menu, under "Data", click "Client Keys (DSN)".
4. Save these values ("DSN", "DSN (Public)", and "CSP Endpoint")- you'll need them in a later step.
5. You'll paste them into one of those two files that got created first.  You can actually provide the same Sentry endpoint for all four variables.

### Configure your application
1. `git clone` the `beiwe-backend` repository to your local computer, and navigate to its `cluster-management/general_configuration` directory.
2. Copy the file `aws_credentials.example.json` to create a new file called `aws_credentials.json`.  Open the new file `aws_credentials.json` and fill in the relevant values from the IAM user you created in the step above.
    ```
    "AWS_ACCESS_KEY_ID" : "",      # Replace this value with your IAM "Access key ID"
    "AWS_SECRET_ACCESS_KEY" : ""   # Replace this value with your IAM "Secret access key"
    ```
3. Copy the file `global_configuration.example.json` to create a new file called `global_configuration.example.json`.  Open the new `global_configuration.json` file and fill in the appropriate values from earlier steps.  You'll need to know:
    * `DEPLOYMENT_KEY_NAME`: The name of the deployment key you generated above (don't include the ".pem" filename extention).
    * `DEPLOYMENT_KEY_FILE_PATH` The absolute filepath (including the filename and ".pem" extension) for where the deployment key is stored on your local computer.  If you're deciding where to store it, a good default location on Linux and MacOS systems is the `~/.ssh/` directory.
    * `VPC_ID`: when you select an AWS region, AWS automatically creates one Virtual Private Cloud (VPC) for you.  To find its ID, go to "Services" > "Networking & Content Delivery" > "VPC".  Under "Resources", you should see a link for "1 VPC" (or a higher number, if you have manually created additional VPCs); click on that link, and then get your VPC ID from the table; it should be formatted like `vpc-6789abcd`.
    * `AWS_REGION` is Amazon's lowercase, hyphenated name for the region you're using.  For example, if your region is "US East (Ohio)", this value should be `us-east-2`; if your region is "Asia Pacific (Sydney)", this value should be `ap-southeast-2`.  You can look up the lowercase, hyphenated names here: http://docs.aws.amazon.com/general/latest/gr/rande.html#elasticbeanstalk_region
    * System 
    ```
    "DEPLOYMENT_KEY_NAME": "",      # (don't include the ".pem" filename extension)
    "DEPLOYMENT_KEY_FILE_PATH": "", # Absolute filepath for where the deployment key is
                                    # stored on your local computer
    "VPC_ID": "",                   # 
    "AWS_REGION": "something like us-east-2",
    "SYSTEM_ADMINISTRATOR_EMAIL": "example@example.com"

* cd into cluster_management
* pip install requirements.txt
* Run python launch_script -help-setup-new-environment
* That creates two files in cluster_management/environment_configuration; those have default settings in them for server types, etc.; you can open those and change the defaults
* 
* You also need the domain of your server; you've gotta paste that into one of those two auto-generated files.

* Call the remaining three commands in https://github.com/onnela-lab/beiwe-backend/blob/django/cluster_management/launch_script.py ; these are '-create-environment', '-create-manager', '-create-worker'.  This automatically generates 2 or 3 more files.

* Set up EB CLI, configure the repo's EB config YAML file, and run `eb deploy`