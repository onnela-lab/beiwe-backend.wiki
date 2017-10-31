### Set up an IAM user with sufficient permissions
*Before you can do anything in the AWS Command-Line Interface (CLI), you need to use the AWS web interface to create an Identity and Access Management (IAM) user with the `AdministratorAccess` policy attached.*

Here's how to do that:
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
* You need a deployment key so that you can SSH from your local machine into the AWS servers you're setting up.*

Here's how to generate one:
1. Go to "AWS services" > "All services" > "Security, Identity, & Compliance" > "IAM"
2. In the left sidebar, under "Network & Security", click "Key Pairs"
3. Click the "Create Key Pair" button, give it a name of your choice, and click "Create".  Your browser should automatically download the private key as a .PEM file.

* Fill in correct values in https://github.com/onnela-lab/beiwe-backend/blob/django/cluster_management/general_configuration/aws_credentials.example.json and https://github.com/onnela-lab/beiwe-backend/blob/django/cluster_management/general_configuration/global_configuration.example.json

### More steps
* cd into cluster_management
* pip install requirements.txt
* Run python launch_script -help-setup-new-environment
* That creates two files in cluster_management/environment_configuration; those have default settings in them for server types, etc.; you can open those and change the defaults
* Go create a Sentry account, grab the DSNs, and paste them into one of those two files that got created.  You can actually provide the same Sentry endpoint for all four variables.
* You also need the domain of your server; you've gotta paste that into one of those two auto-generated files.

* Call the remaining three commands in https://github.com/onnela-lab/beiwe-backend/blob/django/cluster_management/launch_script.py ; these are '-create-environment', '-create-manager', '-create-worker'.  This automatically generates 2 or 3 more files.

* Set up EB CLI, configure the repo's EB config YAML file, and run `eb deploy`