1. In the AWS web console:

    1. boot the newest Ubuntu 16.04 AMI.  Choose a `c5.large` in `us-east-1`.

    2. In "Configure Instance Details", set "Auto-Assign Public IP" to "Enable".

    3. In "Configure Security Group", set it to accept SSH, HTTP, and HTTPS connections from "My IP".

    4. Launch the server, and get its public IP address from the table of EC2 instances.

2. On your local machine:

    1. `cd` into `beiwe-backend/cluster_management`, open an `ipython` shell, and run this:
        ```
        > from launch_script import do_create_single_server_ami
        > do_create_single_server_ami([IP_ADDRESS], [DEPLOYMENT_KEY_FULL_FILEPATH_AND_NAME])
        ```

3. Back in the AWS EC2 instances table, wait until the instance says *Instance State: running* and *Status Checks: 2/2 checks passed*.  Then select the instance, and click "Actions" -> "Image" -> "Create Image".  Make it public, and link to it in the Beiwe Server Setup Wiki page.
