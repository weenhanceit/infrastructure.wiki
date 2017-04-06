1. [Create New Root User, Groups, and Users](Create-Users)
2. [Create Resources](Create-Resources)
    * EC2 Server -- I think this means create an AMI image so we have a repeatable deploy.
    http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html
    * RDS Postgres Server
3. Give Access to Resources -- this is a no-op.
3. Set-Up Downtime/Error/404 Pages -- skipping for now.
4. [First-time Set-Up of New Site on Server]()
4. [Deploy a Static Web Site](Deploy-a-Static-Web-Site)
    * [AWS CodeDeploy](http://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html) seems to do what we need.
    * A deploy needs a `.tar.gz` file, so one needs to add a final build step somewhere in pipeline.
    For a static web site, this is fairly simple
    * The CodeDeploy config allows setting the destination, which is enough to distinguish sites
    * Make sure to take advantage of the permissions section of the CodeDeploy config
5. Edit DNS to point to the site
5. First-time Set-Up for New Site on Server (may be the same steps as above or maybe not)
5. [Deploy a Rails Application](Deploy-a-Rails-Application)
    * Do we need `rbenv` or `rvm`? Probably, since we don't want to couple the apps.
    Ironic that I avoided it for development, but still have to use it in production.
    * A few years ago I read that the Rails folks preferred `rbenv`. Thoughtbot has [a good description of their workflow](https://robots.thoughtbot.com/using-rbenv-to-manage-rubies-and-gems)
    * Point ActiveRecord at the database server
    * Install needs to handle gems, update seed data???, migrations, etc.
    * In the real world, there are probably multiple steps for deploys that require data changes or migrations. How do we automate the detection of this and prevent deploys without their associated changes?
6. [Deploy Another Rails Application]()
10. Monitoring and Alerting

