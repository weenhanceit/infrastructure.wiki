1. [Create Groups and Users](Create-Users)
2. [Create Resources]()
    * EC2 Server -- I think this means create an AMI image so we have a repeatable bottom line
    * RDS Postgres Server
3. [Give Access to Resources]()
4. [Deploy a Static Web Site]()
    * [AWS CodeDeploy](http://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html) seems to do what we need.
5. [Deploy a Rails Application]()
    * Do we need `rbenv` or `rvm`? Probably, since we don't want to couple the apps.
    Ironic that I avoided it for development, but still have to use it in production.
    * A few years ago I read that the Rails folks preferred `rbenv`. Thoughtbot has [a good description of their workflow](https://robots.thoughtbot.com/using-rbenv-to-manage-rubies-and-gems)
6. [Deploy Another Rails Application]()
