# Top-Level Components
* An EC2 instance (t2.micro)
* An RDS Postgres instance

# EC 2 Instance
* Nginx web server
* A "server block" (like Apache's "virtual host") for each static site or application

## Server Block
A server block consists of:
    * An Nginx config file
    * A directory the holds all the files for the site or application.
The site or application can have subdirectories within the top-level directory

## Rails Application
[This section is untested speculation on the author's part.]

* The Rails application uses `rbenv` to maintain its own environment within the server block's directory and subdirectories. This means Ruby and all gems needed are installed under the server block's root directory or subdirectories
* Secrets/environment variables are configured how???
* Puma runs the application. 
Puma needs to be configured for production,
like the obvious use port 80 and/or 443,
use socket for faster communication with Nginx,
etc
* There is one instance (or parent instance) of Puma for each Rails app
* Nginx is configured to be a reverse proxy to Puma.
This means the "server block" config file is a bit different
* Nginx and some of the Puma config is well-described here: https://www.digitalocean.com/community/tutorials/how-to-deploy-a-rails-app-with-puma-and-nginx-on-ubuntu-14-04
* We likely need a `systemd` file for each Rails app. The question might be, though, how does CodeDeploy know how to start and stop an app?

# RDS Postgres Instance
TBD.
