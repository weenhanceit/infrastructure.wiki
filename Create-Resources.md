## Building
REALLY IMPORTANT: This instance has to be created ("launched") with a role (any role name) that will later be used for deployment purposes by AWS CodeDeploy

## As Built
1. Created an Ubuntu 16.04 server backed by EBS
2. Part of that process gave me a `.pem` file, which I put in `~/.ssh`
2. Logged in with: `ssh -i ~/.ssh/weita.pem ubuntu@ec2-52-60-143.50.ca-central-1.compute.amazonaws.com`
    Note that the IP will change on every shutdown. Also, the user is `ubuntu`.
3. Ran the `build.sh` script
