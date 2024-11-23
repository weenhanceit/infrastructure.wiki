Thoughts on how to run services on my server in the basement.

## Goals (January 2024)

* A place to host Rails apps.
* A place to host static web sites.
* Easy Ruby upgrades.
* Easy Rails upgrades.
* Easy Database upgrades.
* Painless certificates.

Kamal 2 does a bunch of the above for me.

## Hosting Rails

* `bundle install`.
* `bin/rails db:migrate`
* Assets compile.

## Static Web Sites

This is a funny one. Do we really have a Docker image for this? It would be really thin, and since they're all the same, and presumably the base image of the other ones, the disk space occupied would be almost zero. RAM, too, in theory. 

All the blog posts that pop up at the top of a search just put Nginx in the container -- actually, they build on the Nginx container and just add the static files. But they're obviously blog posts from people who aren't doing this in production.

## Big Question -- Deploy

What's the story in deploying the image, anyway? How do we get "seamless" transitions (considering that place don't actually get this)?

## Database

Postgres has a major annoyance: Upgrading the software version requires an upgrade to the data files. Upgrades are well-supported, but they're well-supported by having both versions of Postgres installed on the "server" at the same time, which doesn't fit the container model very well.

(https://github.com/weenhanceit/infrastructure/wiki/Postgres-Upgrade.)

Zero-downtime seems to be achieved by the typical replication model: Bring up a new DB, copy a snapshot, start replication, cut-over when done. I'd like to find detailed instructions as I can think of all sorts of details that I'm missing here (e.g. specific timing of things so we replicate _everything_ after the snapshot).

## Silly Thoughts

* If I use Alpine in production, it would be great if it were easy to also deploy Debian. That way if Alpine has a problem, I could just deploy Debian until I resolve it, plus Debian has more tools, if the problem is network-related, for example.

## Nginx
I asked Google about where to put Nginx. I mostly found clueless posts from hobbyists like me, or recognition that it's a difficult question. As I thought, making the static assets from the Rails app available to another container builds in all sorts of tricky dependencies. Putting Nginx in the host makes sense in many ways. It is, after all, the reverse proxy that divvies up requests. You're going to need one anyway, to proxy to the different app containers.

So is this what Traefix is supposed to do?

## Network Architecture (a few years old now)

### A

* Router forwards HTTPS traffic to a given internal IP address.
* Blue and Green have their own IPs, neither of which is the IP the router forwards to.
* As a low effort way to "deploy", although hard to automate, we could just point the router at which of Blue or Green is live.
* Blue and Green each have an Nginx instance that proxies to the various web-exposed services.

### B

* Router forwards to a single instance of Nginx (meaning we're not fault tolerant at Nginx but really?).
* Nginx config switches between blue and green.
* Each app server has its way of doing blue and green.

## Infrastructure Architecture

### A

* Two VMs, Blue and Green. One is always the production VM. The other is to deploy new stuff.
* One Postgres container that keeps its data on the host's file system (so Blue and Green can share it). That means a database cluster. Ouch. Hmmm. If they both use the same data, then how do we test new database configs? We don't. We're not architecting AWS here. Maybe we do the basic replication model and accept a minute or two of downtime to switch. But then we have databases that we can't sync because they have different data. This is not so much on the Docker model as it is inherent in Databases.
* One Nginx container. It has to get its configuration from a folder such that we can add and remove web server containers dynamically (with maybe an `nginx -s reload`).
* One Redis container for each application that needs it. Much complexity is saved by using a default Redis configuration for each application.
* One or more Puma/Rails containers for each application. 
* Static sites are containers that are just volumes? 
* The certificate stuff has to be in the right place, or we learn how to do the new way with it in DNS (less automatable?). (DNS method doesn't work with many DNS providers.) Protocol now follows redirects and does port 443 without checking certs, so maybe it's easier. Need to ensure that Shaw allows port 80 inbound (I don't think it does).

### B

* No VMs. (I really like the idea of fucking around with a VM and destroying it if it's no good.)
* Nginx container or native?

## Build Pipeline

### Static Site

1. Push files to their versions directory.
2. Change the symbolic link.