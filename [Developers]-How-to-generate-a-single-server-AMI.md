1. In the AWS web console:

    1. boot the newest Ubuntu 16.04 AMI.  Choose a `c5.large` in `us-east-1`.

    2. In "Configure Instance Details", set "Auto-Assign Public IP" to "Enable".

    3. In "Configure Security Group", set it to accept SSH, HTTP, and HTTPS connections from "My IP".

    4. Launch the server, and get its public IP address from the table of EC2 instances.