
* Need to install the CodeDeploy agent on the EC2 instance. Added to `build.sh` script based on http://docs.aws.amazon.com/codedeploy/latest/userguide/codedeploy-agent-operations-install.html#codedeploy-agent-operations-install-ubuntu and what was already installed
* The deploy comes from Github or S3. We'll use Github
* You need to create an instance profile and attach it to the EC2 instance, so the instance has the info and credentials to get the code from Github. We have to do that pre-launch, and I think "launch" means when the instance was created. http://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-create-iam-instance-profile.html?icmpid=docs_acd_console_firstrun
* You need to tag the instance (http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_Tags.html#Using_Tags_Console).
Tags are just strings and "have no semantic meaning" to AWS, but they are used to connect policies to instances, for example.

