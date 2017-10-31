### Set up an IAM user
Before you can do anything in the AWS Command-Line Interface (CLI), you need to use the AWS web interface to create an IAM user with `AdministratorAccess` permission.  Here's how you do that:
1. Log in to the AWS web GUI (https://signin.aws.amazon.com/console)
2. Go to "AWS services" > "All services" > "Security, Identity, & Compliance" > "IAM"
3. Click "Create individual IAM users" > "Manage Users"
4. Click "Add User"

"IAM and Access Management", create an IAM user, click "Attach existing policy", and add the `AdministratorAccess` permission.