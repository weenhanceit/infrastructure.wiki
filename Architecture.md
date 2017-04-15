# Top-Level Components
* An EC2 instance (t2.micro)
* An RDS Postgres instance
* Investigate how to get a more stable IP.
The standard EC2 instance gets a new IP on each start

# EC 2 Instance
* Nginx web server
* A "server block" (like Apache's "virtual host") for each static site or application

## Server Block
A server block consists of:

* An Nginx config file
* A directory that holds all the files for the site or application.

The site or application can have subdirectories within the top-level directory

## Rails Application
[This section is untested speculation on the author's part.]

* For a while I thought the Rails application would have to use `rbenv`. However, I'm no longer so sure.
You can have lots of different versions of gems installed on one system.
The `Gemfile.lock` is what configures the application to use the right gems.
* Secrets/environment variables could be configured in each application's `systemd` `.service` file
* Puma runs the Rails application
* There is one instance (or parent instance) of Puma for each Rails app,
responding to a different port,
or using domain sockets.
I wasn't able to get domain sockets working,
but I might know what to do.
* Nginx is configured to be a reverse proxy to each instance of Puma,
mapping ports 80 and 443 to the appropriate ports for the instance of Puma for the app
* There is one instance of Nginx on the server
* The means the "server block" config file is different
compared to the one for a static site
* Nginx and some of the Puma config is well-described here: https://www.digitalocean.com/community/tutorials/how-to-deploy-a-rails-app-with-puma-and-nginx-on-ubuntu-14-04
* We need a `systemd` file for each Rails app
* In the CodeDeploy config file for the app we set how to start and stop Puma for the app

### Nginx

### Puma
I couldn't get this to work, and it may no longer be needed:

We activate the sockets separately from Puma,
so that we can restart Puma and the sockets won't lose any messages.
Users won't perceive anything other than perhaps a slight delay
when we deploy new versions of the application.

What this means is a `systemd` service file for each web site,
to start and stop Puma for the site,
and a `systemd` socket file for each web site as well.

Puma needs to be configured for production,
like which port it's using to talk to Nginx,
use socket for faster communication with Nginx,
etc

# RDS Postgres Instance
* Create a security group to control which source IPs (e.g. EC2 instances) and ports can talk to the RDS instance
* May have to ensure that Amazon isn't "helpfully" copying the data to a jurisdiction
that our customers wouldn't be happy with

RDS doesn't allow us to make someone a Postgres superuser.
The following allows users to create databases, but not see each other's databases:
```
create role *user* with createdb login password '*password*';
grant rds_superuser to *user*;
```
It remains to be seen if the above allows disabling foreign key constraints,
which is why Postgres Rails database users need superuser.
(We should really just give the user permission to disable foreign key constraints,
if that's really all they need.)

