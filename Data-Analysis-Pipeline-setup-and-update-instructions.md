# Beiwe Data Pipeline Documentation

## How the Data Pipeline code runs

* There are five ways to run code: `hourly`, `daily`, `weekly`, `monthly` and `manually` (the first four are run regularly and automatically by a cron job with no user interaction; the fifth is run by clicking a button on the Beiwe web interface's View Study page).  In the [Beiwe-Analysis repo](https://github.com/onnela-lab/Beiwe-Analysis/), on the `pipeline` branch, in the `/Pipeline` directory, there are five corresponding Python files: `hourly.py`, `daily.py`, `weekly.py`, `monthly.py`, and `manually.py`.

* The contents of each `[SCHEDULE].py` file dictate what code gets run on that schedule.  For example, every day, the `daily` job triggers, and it runs the file `daily.py`.  Each `[SCHEDULE].py` file contains example code and an explanation of what is provided in the runtime environment.

* When one of the five schedules triggers (is called by a cron job or by someone clicking the Manual Job button in the web interface), the Beiwe server starts up a new Amazon EC2 server using AWS Batch, and has that EC2 server run a Docker container that includes the code in the Beiwe-Analysis repo.  It calls the code in the appropriate `[SCHEDULE].py` file, and when that code completes, it allows the EC2 server to be shut down.

* The five schedules share Python requirements files in the `Beiwe-Analysis/Pipeline` directory.  Any requirements for running any python2/python3 code must be put in the corresponding `pythonX_requirements.txt` file in the `/Pipeline` directory. The same requirements file will be used for the timed jobs and the manual jobs, so put *all* requirements there.

* For your scheduled job to download raw/chunked data from Beiwe and upload pipeline output data back into Beiwe:
    * To download the raw data, use the `Beiwe-Analysis/Pipeline/utils/download_s3_files.py` script. It takes one argument: the name of a local `.zip` file which the raw data will be placed into. The file does not have to exist before calling the script.

    * To upload processed data, use the `upload_file_to_s3()` function in the `Beiwe-Analysis/Pipeline/utils/upload_s3_files.py` script; call `upload_file_to_s3()` on every file you want to upload. In that script, the `upload_file_to_s3()` function takes three arguments: the name of the local file which the processed data is in, the name of the remote file that it will be uploaded to, and the tags that should be attached to the file after it's on S3. The local file needs to exist before calling the script, or it will error. The remote file name should be unique; the easiest way to achieve this is to include a timestamp.

* Right now, Beiwe is only configured to handle one Data Pipeline Docker container existing at one time.  This means that if you want different code to be run for different repos, you have to encode that logic in the appropriate `[SCHEDULE].py` file (commented-out examples are included in each file).


## Running the Data Pipeline code locally
_It's useful to configure and test your Data Pipeline code locally before beginning the process of deploying it to a Docker container that'll be run on the server._

As long as you provide correct credentials, running your code locally pulls real raw/batched data from the actual Beiwe server and pushes real Pipeline output data back to the actual Beiwe server; it just runs the Beiwe-Analysis code itself on your local computer instead of inside a Docker container on an EC2 server in an AWS Batch job.

Currently, you need to deploy a Docker container to the server and run it at least once for a schedule before you can run your code locally for that schedule.  This is because to read Beiwe data, the Pipeline code needs to access credentials stored in [AWS Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-paramstore.html), and the scheduler running on the Beiwe server is what puts those credentials into AWS Parameter Store in the first place.  Therefore, if you haven't yet run a particular job (like `monthly.py`), there won't yet be any credentials in the Parameter Store for that job, and your local code won't be able to read data from Beiwe.

In order to run the code locally:

* Git clone the [Beiwe-Analysis repo](https://github.com/onnela-lab/Beiwe-Analysis/):
    ```bash
    git clone git@github.com:onnela-lab/Beiwe-Analysis.git
    ```

* Set several environment variables. Here is example shell code to set these variables:
    ```bash
    export study_name="My Test Study"
    export study_object_id="584b042c2dd65714f0a8c3f4"
    export access_key_ssm_name="beiwe-daa-key-0"
    export secret_key_ssm_name="beiwe-daa-key-1"
    export region_name="us-west-2"
    export server_url="https://mystudy.beiwe.org"
    export FREQ="manually"
    ```
    `access_key_ssm_name` and `secret_key_ssm_name` are defined in `beiwe-backend/pipeline/configs/aws-object-names.json`.

    `region_name` needs to match the region in which you've set up AWS Parameter Store.

    `server_url` is the address of the Beiwe server you've set up.

    You have to run this step every time that you run this code from a new shell. If you are unsure if you have to run this step, run `echo $FREQ` and see if it has a value; if it does, you probably don't have to.

*   You will also have to set up your Amazon AWS configuration in order to download and upload data. You do this by running `aws configure` and then entering your credentials at the prompts. You only have to do this once.

*   If you have not installed requirements, run:
    ```bash
    pip3 install -r Beiwe-Analysis/Pipeline/python3-requirements.txt
    ```
     You only have to do this once.

*   To run the actual code, run the following line of shell code from the directory containing the Beiwe-Analysis folder:
    ```bash
    /bin/bash Beiwe-Analysis/Pipeline/utils/runner.sh
    ```

## Creating and deploying Docker containers to run the Data Pipeline code on the server

Once your code works locally, package it in a Docker container and deploy it to AWS.  The pipeline deployment script pulls code from a Git repo, packages it in a Docker container, and pushes that Docker container to Amazon's Elastic Container Service.

Currently, the pipeline deployment script pulls code from the Beiwe-Analysis repo's `pipeline` branch.  You can change this in the file `pipeline/configs/git-repository-info.json` in the `beiwe-backend` repo.  To deploy your own code, we recommend forking the Beiwe-Analysis repo, checking out the `pipeline` branch, editing the `/Pipeline/[SCHEDULE].py` files, committing the changes to your own public fork of the Beiwe-Analysis repo, editing `beiwe-backend/pipeline/configs/git-repository-info.json` to point to your repo, and then running the pipeline deployment script with the instructions below.

1.  Create an IAM Role with the necessary permissions for running the deploy script.
    1.  Go to <https://console.aws.amazon.com/iam/home?#/policies$new>.
    1.  Select the _JSON_ tab.
    1.  Replace the existing text with the following blob (NOTE: last updated on 2019-5-12):
        ```json
                {
          "Version": "2012-10-17",
          "Statement": [
            {
              "Sid": "VisualEditor0",
              "Effect": "Allow",
              "Action": [
                "iam:CreateInstanceProfile",
                "iam:GetRole",
                "ec2:DeregisterImage",
                "ec2:TerminateInstances",
                "iam:GetInstanceProfile",
                "ec2:CreateImage",
                "iam:CreateRole",
                "ec2:RunInstances",
                "ec2:CopyImage",
                "iam:PutRolePolicy",
                "iam:AddRoleToInstanceProfile",
                "ec2:DescribeSecurityGroups",
                "ec2:DescribeImages",
                "iam:PassRole",
                "batch:*",
                "ec2:CreateSecurityGroup",
                "ecr:*",
                "ec2:DescribeSubnets"
              ],
              "Resource": "*"
            }
          ]
        }
        ```
    1.  Click _Review policy_.
    1.  Enter a name (we recommend 'BeiwePipelinePolicy') and click _Create policy_.
    1.  Go to <https://console.aws.amazon.com/iam/home?#/roles$new?step=type&selectedService=EC2&selectedUseCase=EC2>.
    1.  Click _Next: Permissions_.
    1.  Select the box to the left of the name of the policy you just created. You may need to type the name in the search bar for it to show up.
    1.  Click _Next: Review_.
    1.  Enter a role name and click _Create role_.
1.  Create an EC2 instance to run the deploy script on.
    1.  Go to <https://[YOUR-REGION-NAME].console.aws.amazon.com/ec2>, where `[YOUR-REGION-NAME]` is replaced with the name of a region you use (e.g. `us-east-2`).
    1.  Click _Launch instance_ (about halfway down the page).
    1.  Select the first _Amazon Linux AMI_ option.  (Do not select Amazon Linux 2, it is not supported at this time.)
    1.  Select the box to the left of _Compute optimized | c4.large_. You will need to scroll down for it to appear.
    1.  Click _Next: Configure Instance Details_.
    1.  Set IAM role to be the name of the role you created in the previous step.
    1.  Click _Review and Launch_.
    1.  Click _Launch_.
    1.  In the dialog that appears, choose or create an SSH key pair that you will use in the next step. If choosing an existing key pair, check the _I acknowledge..._ box.
    1.  Click _Launch Instances_.
    1.  The next page that loads will have a text box with the text _The following instance launches have been initiated_. Click the link immediately after that; it should look something like `i-0383b7cd6eecfa393`.
1.  Run the deploy script.
    1.  In the screen that opens upon clicking the link in the previous step, wait until the `Status Checks` column says `2/2 checks passed`. This may take several minutes. Go get a snack.
    1.  Copy the text in the column `Public DNS (IPv4)`. Make sure you expand the column if necessary to get the full text.
    1.  Open a bash shell on your computer.
    1.  Run the following code in the shell:
        ```bash
        ssh -i [PRIVATE-KEY-FILELOC] ec2-user@[DNS]
        ```
        where `[PRIVATE-KEY-FILELOC]` is the location of the private key for the instance you just created, and `[DNS]` is the text you copied in the previous step.
    1.  If you see a prompt asking `Are you sure you want to continue connecting (yes/no)?`, type `yes` and press enter.
    1.  Run the following code in the shell, one line at a time:
        ```bash
        sudo yum install -y gcc git python-setuptools python-devel postgresql-devel
        git clone https://github.com/onnela-lab/beiwe-backend.git --branch master
        sudo pip install -r beiwe-backend/Requirements.txt
        sudo pip install -r beiwe-backend/pipeline/requirements.txt
        ```
        (The second set of pip installs may be redundant and may not install anything.)
    1.  If you want to you can specify certain parameters to the pipeline deploy process here, you can find the parameters in the json file ```pipeline/configs/aws-object-names.json``` If you are troubleshooting deployment problems you may need to modify comp_env_name, job_defn_name, job_name, queue_name, and security_group in order to create new, non-conflicting assets for your AWS entities.  If you do this
        1. If you are deeply troubleshooting pipeline deployment the list of AWS entities to delete between full deploy attempts is (roughly in this order): AMIs generated by the pipeline script, snapshots used during AMI generation, the IAM roles used by pipeline (default names: AWSBatchServiceRole, ecsInstanceRole), your data pipeline security group (default name is data-pipeline-security-group), the AWS ECS cluster, the AWS Batch Job Queue, and the AWS Batch Compute Environment (the compute environment can take ages to delete, recommend you change its name in each successive deployment attempt).  
        1. Finally, if you set any of those custom values above you need to deploy those as configuration settings to all of your servers.  You do this via the online console for the elastic beanstalk servers, and modify the remote_db_env file for your worker-manager servers.

    1.  If you are setting up your Beiwe Data Pipeline for the first time you will need to run the full setup script. Note that if you don't edit ```pipeline/configs/aws-object-names.json``` to contain a value for ```server_url``` the script will prompt you for the domain of your Beiwe cluster.

        1.  Run the following line of code:
            ```bash
            python beiwe-backend/pipeline/setup_batch.py
            ```
        1.  When that has completed, you should see the line `Job definition created` printed.
    1.  If you already have the Beiwe Data Pipeline set up, and you want to update the code it is executing (again, partway through this script will prompt you for the domain of your Beiwe cluster): 
        1.  Run the following line of code:
            ```bash
            python beiwe-backend/pipeline/update_docker.py
            ```
        1.  When that has completed, you should see the line `Docker pushed` printed.
    1.  You can now exit the SSH session by typing `logout` and pressing enter.
1.  Terminate the EC2 instance.
    1.  Go to <https://[YOUR-REGION-NAME].console.aws.amazon.com/ec2> again.
    1.  At the top, you should see a link with the text `[X] Running Instances`, where `[X]` is a number. Click on that link.
    1.  Find the instance with the name you gave your EC2 instance earlier, and select the box to the left of the instance name.
    1.  Click _Actions_, then _Instance State_, then _Terminate_.

_Congratulations! You have set up your Beiwe Data Pipeline!_
