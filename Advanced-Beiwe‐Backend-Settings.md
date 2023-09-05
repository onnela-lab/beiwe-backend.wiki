The Beiwe-Backend contains some advanced settings that can be set by changing the values of various environment variables. There are two places to make these changes, one will apply to your data-processing servers, the other to your web-facing Elastic Beanstalk servers.

## Elastic Beanstalk
1. Log in to the [AWS Console](https://signin.aws.amazon.com/console), navigate to the Elastic Beanstalk console in the appropriate region. It will look similar to this:
<img src="https://github.com/onnela-lab/beiwe-backend/assets/1715982/4d9a85a8-d2fb-49f9-a183-ebe6372af6a8" width="50%" height="50%">


2. Click on the appropriate Elastic Beanstalk Environment to bring you to its main console page. On the left-hand side click on configuration. 
<img src="https://github.com/onnela-lab/beiwe-backend/assets/1715982/47978441-f18a-4698-97b0-01b85c75b795" width="12.5%" height="12.5%">

3. Scroll to the Environment Properties section.  You will see various variables that should be familiar from your deployment environment setup. Configuring advanced settings means making additions or changes to these values.