Memory before creating a VM for Docker (`free -h`):

```
              total        used        free      shared  buff/cache   available
Mem:          7.6Gi       3.3Gi       1.4Gi       2.0Mi       2.9Gi       4.0Gi
Swap:            0B          0B          0B
```

Memory after creating another VM with 2 GB RAM:

```
              total        used        free      shared  buff/cache   available
Mem:          7.6Gi       4.7Gi       606Mi       2.0Mi       2.4Gi       2.7Gi
Swap:            0B          0B          0B
```

Memory after create another VM with 3 GB RAM. Also, the host is now 24.04.1:

```
               total        used        free      shared  buff/cache   available
Mem:           7.6Gi       6.4Gi       482Mi       1.9Mi       1.0Gi       1.2Gi
Swap:             0B          0B          0B
```

1. Created the VM from 22.04.3. [Update] Created one from 24.04.1. Set macvtap device to: `enp0s31f6`. This appears to be a magic number I got from somewhere and use forever.
1. DON'T DO THIS! The fucked-up Snap installation is out-of-date and has major bugs. I don't know how many hours I wasted on this. Don't _ever_ install anything with Snap! Installed Docker as part of the installation.
1. Google for the [instructions to install Docker](https://docs.docker.com/engine/install/ubuntu/) from Docker `apt` repos.
1. Wanted to add `reid` to the `docker` group, but the group didn't exist.
1. Do the steps [here](https://docs.docker.com/engine/install/linux-postinstall/).
1. `sudo groupadd docker`.
1. `sudo usermod -aG docker $USER`.
1. If you have to use Snap, then, because Fuck Canonical:
    ```
    sudo snap disable docker
    sudo snap enable docker
    ```
1. Log out and back in. Or `newgrp docker`.
1. `docker run hello-world`.

[The default Ubuntu install uses LVM, and the LVM helpfully says, "well, if you want an LVM, you want to add space later." WTF? If you say, "later with the LVM stuff," it will use the whole disk.]

I gave the VM 12 GB [24.04 25 GB no it has 12 GB WTF?] of disk. That's maybe not enough. Docker takes about 1.2 GB just for the executables. Snap takes 1.8 GB in `/snap`. That's still rather a lot, I feel. The VM that has the apps now is using about 11 GB, so about the same. Presumably the savings start to happen after I have more containers running (but when will I have more apps).

## Install Kamal on Laptop

I want this everywhere. Do I install it as `root`? Probably.

```bash
gem install kamal
```

If installing like the above, you need to add to your `PATH`. The executable is in `~/.gem/bin/`.


## Configuring

`accessories` is how you set up things like the database server.

There's a command to test the registry set-up, and the registry set-up isn't as easy as they lead you to think: `kamal registry login`.

`config.yml` is YAML, so you have to be really careful about indentation. The example file that's generated makes it easy to uncomment without really thinking about the level of indentation.

It looks like accessories run on `roles`, and the `role`s are defined in the `servers` section. I haven't explored why you define an accessory on a `host` or `hosts`.

I spun my wheels a long time on secrets. In the end, I chose to use the `.env` approach. _If you use Kamal and `dotenv` correctly_, Kamal will take what's in your `.env` and arrange for it to be in a file in the host that can be used to pass the environment to the container. What no one tells you is that you have to prefix your commands with `dotenv`, like so:

```bash
dotenv kamal deploy
```

## Something



Kamal in a 3 GB RAM Ubuntu 24.04 VM:

```
               total        used        free      shared  buff/cache   available
Mem:           2.8Gi       1.1Gi       217Mi        29Mi       1.9Gi       1.8Gi
Swap:          2.3Gi       268Ki       2.3Gi
```

Disk:

```
Filesystem                         Size  Used Avail Use% Mounted on
tmpfs                              292M  1.7M  290M   1% /run
/dev/mapper/ubuntu--vg-ubuntu--lv   12G  7.9G  2.8G  75% /
tmpfs                              1.5G     0  1.5G   0% /dev/shm
tmpfs                              5.0M     0  5.0M   0% /run/lock
/dev/vda2                          2.0G   95M  1.7G   6% /boot
tmpfs                              292M   12K  291M   1% /run/user/1000
```

## Traefik

LOL. Kamal 2 doesn't use Traefik. Useless bit of learning follows.

https://doc.traefik.io/traefik/getting-started/install-traefik/.

Copy the config file from the install page:

```
wget -O traefik.yml https://raw.githubusercontent.com/traefik/traefik/v2.10/traefik.sample.yml
```

This following is a security issue for production, but I want to see the dashboard:

Edit `traefik.yml` so that this part looks like this:

```
api:
  # Enable the API in insecure mode
  #
  # Optional
  # Default: false
  #
  insecure: true

  # Enabled Dashboard
  #
  # Optional
  # Default: true
  #
  dashboard: true
```

(Make sure you say `dashboard: true`.)

Use the Docker image:

```
docker run -d -p 8080:8080 -p 80:80 -v $PWD/traefik.yml:/etc/traefik/traefik.yml traefik:v2.10
```

Browse to `http://docker-test:8080/dashboard/` and you should see the dashboard. Navigate around in it to see things like the services running. (We made the VM with tap networking, and the Traefik container is listening to the VM's ports 8080 and 80. I guess we'd need to add 443 as well.)

You need to run the different containers from `docker compose`. You can run `up` on specific services at different times. Starting them individually by `docker` alone is missing something that Traefik must use to discover the services. Ah, for sure one thing is that the label was getting something from the environment when running in `docker compose`. (See what back ticks do in a YAML file -- they get the value from the environment for the thing in between the back ticks.)

With everything in one `compose.yml` file, just run `docker compose up -d` to run everything in the `compose.yml` and daemonize it. If you add `restart: always` to each service in the `compose.yml`, the services will start when the Docker service starts, i.e. on boot of the server.

Ideally, I think I'm going for a world where each app is its own `compose.yml`, but they're all on the same network. I'm pretty sure I can do that, but I don't know how.

## Total Adventure Getting Dockerfile Right

So I took the Rails `Dockerfile` and dropped it in the ACE website app.

* The Dockerfile seems to be built for the latest way Rails deals with the front-end. So it doesn't leave `npm` and `yarn` in the image. It just uses them to build the assets and then finishes the image from an earlier layer. I had to explicitly copy the executables after they were built. [Edit.] I'm not sure what I meant by the preceding, because the build should build the assets and then we don't need `npm` or `yarn` anymore.
* The `docker-compose.yml` (maybe this can just be `compose.yml` now?) for production is quite different from my development one. The secrets that are set in `.env` do _not_ get passed automatically to the containers. You have to have entries in the `environment` thingy that explicitly set the container's environment to `docker compose`'s environment.
* This experience shows how I didn't really understand Docker and Compose when I built the development images. I would like to understand better when the container is re-created. I may be able to leave more of the gems and cached stuff in the container, rather than in the local file system. 

## Getting it Going

Eventually, I got the to point where `docker compose up -d` would start all the containers, and start the Rails server. Although I had kind of hand-initialized the database, so I should probably destroy the volume and see if it all comes up nicely now.

On the Traefik VM, `curl -H ace.traefik.localhost localhost:3000` will get the Ace homepage.

## Thoughts on Overall Architecture

I was thinking that Kamal was, in a sense, behind Traefik. But it's more like:

- Kamal provisions operating system instances, like we would have done with Chef or Puppet, although Kamal is much simpler.
- One of the things Kamal provisions is Traefik (Where? Is that what the "primary" server is for?).
- Individual services are run by Kamal as Docker containers. I'm guessing that Kamal just runs everything itself through command line arguments to Docker. It can probably skip Docker Compose, although some of the Kamal configuration looks very similar to `docker-compose.yml` syntax.

So Kamal is on top of the O/S, Traefik, and Docker. Still unknown: Who load balances? Is there a master Traefik in front of the O/S instances?

## Random Notes

fly.io seems to be an interesting option. https://fly.io/ruby-dispatch/flyio-heart-kamal/ claims it's even similar to Kamal.

## Outstanding Questions

Kamal 2 questions:

* How to run Kamal logging in as a regular user and not `root`? Looks like you just install Docker by hand, which I did: https://kamal-deploy.org/docs/configuration/ssh/. Then set the SSH user in the config file.

Kamal 1 questions. Some are still valid:

* What's a good way to test this? I want to be able to look like I'm coming to the same IP with different URLs, like I do now with Nginx figuring out where to route the request. But I want to do this while the real sites are still live and DNS is pointing where it should. I know how to make the requests from `curl`, but I'd like to do it from the browser. Did I figure out how to do that? Looks like maybe just host file, although maybe I can make a Chrome profile to use a different host file.
* How to build Rails docker containers that run migrations and build assets?
* Put Traefik in front of a bunch of containers in a VM, rather than services on separate machines?
