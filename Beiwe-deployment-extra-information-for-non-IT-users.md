*This wiki is intended as an extra help guide for users who are not familiar with setting up research platforms. It is meant to be read alongside [Beiwe main deployment guide](https://github.com/onnela-lab/beiwe-backend/wiki/Deployment-instructions#beiwe-aws-setup-and-deployment-instructions).*
*For any further IT aid, please contact:*

*Note that Beiwe robust setup currently supports Linux, MacOS, and Windows Subsystem for Linux only.* 

*To install linux subsystem on a Windows 10 OS, [click here](https://docs.microsoft.com/en-us/windows/wsl/install-win10) for a guide.* 

# Quick setup (single-server AMI)
This setup is only recommended for small studies, such as those with less than 20 participants. For larger studies, robust setup is strongly recommended. 

### Launch your server from the public Beiwe AMI

1. **Log in to your Amazon Web Services account, or create one** by going to https://aws.amazon.com and clicking "Create an AWS account".

2. **Click this link to launch the most recent Beiwe AMI:** [Beiwe_v0.2 (ami-d97ddea6).](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#LaunchInstanceWizard:ami=ami-d97ddea6)  

  The following screenshots take you through the key parts of AWS launching process:  
    
  1. Step 2:  
  ![](https://github.com/lennku/beiwe/blob/master/1.PNG) 

  2. Step 3:  
  ![](https://github.com/lennku/beiwe/blob/master/2.PNG)  

  3. Click through to Step 6.

  4. Step 6:
  ![](https://github.com/lennku/beiwe/blob/master/3.PNG)  

  5. Click on "Review and launch" on the bottom right, then click on "Launch" to launch the instance. You will be asked to select an existing key pair or create a new key pair for the instance. This key pair is used to securely access your instance in the future. If you are setting up AWS instance for the first time, go ahead and choose "Create a new key pair" in the drop-down menu, and give the key pair a name, such as "beiwekey". Then download the key pair (make sure to keep it in a safe place, such as in `~/.ssh` directory).  
  
  ![](https://github.com/lennku/beiwe/blob/master/3b.PNG)


3. **At this point, you should be able to see and log in to the web interface on your new Beiwe server.**  
Finding IPv4 Public IP:  
![](https://github.com/lennku/beiwe/blob/master/4.PNG)  

Enter this public IP in the browser address bar, it will take you to the web interface for Beiwe. Now, you can log in to Beiwe with the username `admin` and password `admin`.  

### Configure security and data storage on your server

1. **SSH into your instance.**  
Finding IPv4 address:  
![](https://github.com/lennku/beiwe/blob/master/5.PNG)

Filepath of your SSH key should be something like `~/.ssh/beiwekey.pem` depending on where you saved the key pair in **Step 2**.

2. **Replace Flask's secret key with a random string.**  
After you ssh into your instance, you should be on your AWS server. From here, you can run the next lines in the directions:  
      ```
      $ sed -i -r 's/replace_with_random_string/'$(cat /dev/random | tr -dc \"a-zA-Z0-9\" | fold -w 32 | head -n 1)'/g' ~/beiwe-backend/config/remote_db_env.py
      ```
      
      ```
      $ touch $HOME/beiwe-backend/wsgi.py
      ```

3. **Point your domain name to this server.**  
Apache is a very commonly used open-source web server software. This first line of code allows entry into Apache configuration file:  
        ```
        $ sudo nano /etc/apache2/sites-enabled/000-default.conf  
        ```
        
4. **Add an SSL Certificate.**  
SSL certificates provide secure and encrypted communications between your server and the internet browser. This is particularly important when participants need to enter sensitive and private information over the internet.  
SSL certificates can be added using [Certbot](https://certbot.eff.org/lets-encrypt/ubuntuxenial-apache). Follow the instructions on this link to obtain a certificate and edit your Apache configuration to enhance security with Certbot.  

5. **Reset the password**  
Following the directions, make your admin account more secure with a custom password.  

6. **Attach an S3 bucket**:

    i. For more directions on how to create an S3 bucket, click on this link: [AWS guide for creating S3 bucket](https://docs.aws.amazon.com/AmazonS3/latest/gsg/CreatingABucket.html)

    ii. Go to [AWS Users page](https://console.aws.amazon.com/iam/home?region=us-east-1#/users) to add users. 
    ![](https://github.com/lennku/beiwe/blob/master/6.PNG)  
    
    Then click 'Next: Permissions'.  
    Click on 'Create Group', give a name to your group, then click on 'Create policy'.  
    
    ![](https://github.com/lennku/beiwe/blob/master/7.PNG)  
    
    Click on 'JSON' tab, then add the code as indicated in the main deployment guide.   
    
    ![](https://github.com/lennku/beiwe/blob/master/8.PNG)  
    
    After creating the user, save 'Access key ID' and 'Secret access key' for Step iii. 
    
    ![](https://github.com/lennku/beiwe/blob/master/9.PNG)  

Follow **Step 7** and **Step 8** to complete your Beiwe setup and start enrolling participants!

***

# Robust, scalable setup (configuring a server cluster)

### Create an Amazon Web Services (AWS) account  

### Obtain a domain name  
You can obtain a domain name from several domain registrars, such as [godaddy.com](https://www.godaddy.com/), [name.com](https://www.name.com/), [namecheap.com](https://www.namecheap.com/), [Amazon Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/registrar.html), etc. 

### Set up an IAM user with sufficient permissions

1. If you are using us-east-1 servers, click on the following to go straight to the [AWS IAM page](https://console.aws.amazon.com/iam/home?region=us-east-1#/users). If you are using other regions, simply replace `region=us-east-1` in the link with your AWS region. 

2. Add a new user:  
![](https://github.com/lennku/beiwe/blob/master/6.PNG)  
Attach existing policies directly and choose 'AdministratorAccess':  
![](https://github.com/lennku/beiwe/blob/master/10.PNG)  

3. Download or copy the generated credentials:  
![](https://github.com/lennku/beiwe/blob/master/9.PNG)  

### Generate a deployment key

1. This is a similar process as Step 2, Part 5 in the Quick setup process, click here for a [AWS guide on what key pairs are and how to create them](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html).

### Create a Sentry account  
Your sentry account will help you monitor for any errors in your server. 

3. Finding 'Project Settings' and 'DSN':  
![](https://github.com/lennku/beiwe/blob/master/11.PNG)  

### Configure your application
1. `git clone` is a command for copying a repository on GitHub to your local computer. You will need to have [**Git terminal**](https://git-scm.com/downloads) installed. (For more information on cloning, read [this guide on GitHub](https://help.github.com/articles/cloning-a-repository/). 

2. Make sure you have Python 3.6 (or later) installed. Python 2 has been "end-of-life'd" as of Jan 1, 2020.  The Beiwe code base now requires Python 3. To test your machine's configuration you will need to check the versions of python you have access to.  In a terminal type `python --version`, if you have a version of python 2 you should check if you have Python 3 installed by entering `python3 --version`. If you have `python3` then you may need to enter `python3` and `pip3` in place of `python` and `pip` wherever they appear in this guide.  The Devs: we use `pyenv` to handle multiple (many and arbitrary) versions of python on one machine, you can install it [here](https://github.com/pyenv/pyenv-installer).

2. You may want to set up a Python 3 virtual environment specifically for your beiwe directory using virtualenv. Click here for a tutorial on [creating virtual environments](https://packaging.python.org/tutorials/installing-packages/#creating-and-using-virtual-environments). If you are using pyenv you should probably use pyenv-virtualenv as it integrates / tends to override virtualenv (it is installed automatically if you used the install link above).

3. Example screenshot, insert your own key ID and key instead of the red letters:
![](https://github.com/lennku/beiwe/blob/master/12.PNG)  
Be sure to change the file name to `aws_credentials.json`.

4. Example screenshot, insert your own information instead of the red letters:  
![](https://github.com/lennku/beiwe/blob/master/13.PNG)  
Be sure to change the file name to `global_configuration.json`.

5. You can check if you have `pip` by typing `pip` into the bash terminal and press `enter`. If you do not have `pip`, the system will return `The program 'pip' is currently not installed`. You can install it easily via the directions [here](https://pip.pypa.io/en/stable/installing/).  (The Devs: remember, you may need to use `pip3`.)
You should see the following first few lines of output after running the code:  
![](https://github.com/lennku/beiwe/blob/master/14.PNG)  

6. Give your environment a name, such as `beiwe-env`, and press `enter`.  
If you encounter *Permission: denied*, try running the following code:
```
$ pip install -r launch_requirements.txt --user
```

6. Designate a name for your environment, such as `beiwe-env`.
![](https://github.com/lennku/beiwe/blob/master/15.PNG)  

You should see the following first few lines of output:  
![](https://github.com/lennku/beiwe/blob/master/15b.PNG)  

7. Example screenshot for `[YOUR-ENV-NAME]_beiwe_environment_variables.json`, insert your own information instead of the red letters:  
![](https://github.com/lennku/beiwe/blob/master/16.PNG) 

8. Follow the rest of the instructions to finish robust deployment.  
When you have successfully set up the environment, you should receive an email from Amazon notifying you of your subscription to the environment. 

If you are using Windows subsystem for linux, ensure that all the files in `cluster_management/pushed_files` are in UNIX format. You can change these files to UNIX format with [Notepad++](https://notepad-plus-plus.org/) application (Edit >> EOL Conversion >> Unix).

You should see the following first few lines of output when you create your environment:
![](https://github.com/lennku/beiwe/blob/master/16b.PNG) 

*Please note that in the event you wish to terminate the environment, ensure on the AWS console that you have terminated the environment, RDS, and S3 buckets, otherwise your AWS will continue to incur charge. Also note that You may need to delete the security groups as well before you can successfully terminate the environment and RDS. These components can all be found using the search bar at the top of the page in AWS console. 

### Set up the AWS Elastic Beanstalk Command-Line Interface (EB CLI)  
1. For more information and help on installing EB CLI, use this [link](https://gist.github.com/navid-taheri/7d6879df3446b38b864fcb7ac1b04ab3
).  

2. The supported platforms are listed [here](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/concepts.platforms.html), scroll down to find the one for Python 2.7. Use the highlighted platform name as `default_platform` in the `config.yml` code. The platform names are constantly changing/updating, so be sure you use the most current and supported platform on this page.  
The most current platform at time of writing this wiki:
![](https://github.com/lennku/beiwe/blob/master/17.PNG)

Example screenshot for `.elasticbeanstalk/config.yml`, insert your own information instead of the red letters:  
![](https://github.com/lennku/beiwe/blob/master/18.PNG)  

Follow the rest of the instructions, and you should now be able to update your deployment anytime using the command line.  

3. Example output from `eb init`:  
![](https://github.com/lennku/beiwe/blob/master/19.PNG)  

4. You may encounter an `ERROR: This branch does not have a dfault environment`. In which case, use the following code: 
```
$ eb deploy [YOUR-ENV-NAME]
```

### Configuring DNS  
Finding load balancer on AWS console:  
![](https://github.com/lennku/beiwe/blob/master/20.PNG)

Add load balancer URL to DNS subdomain, for example, subdomain `beiwe`:  
![](https://github.com/lennku/beiwe/blob/master/21.PNG)

***

*This concludes the extra information page. For any further IT aid, please contact:*