It's too hard to go all at once to a Docker solution for hosting. Try just doing something similar to what we have on Amazon.

The high-level architecture is:

* A VM for Postgres. The internet suggests 2 GB RAM minimum, but also suggests using less is fine, especially if your total amount of data is never going to get that big. 
* A VM for applications, built just like the VM we built on Amazon, but a bit bigger in RAM. The current AWS machine has 8 GB disk and 1 GB RAM.
* Another VM for applications, with Ubuntu 20.04. (Later, but need to consider it for sizing now.)
* Eventually, another VM for trying Docker solutions.
* The router routes incoming HTTP(S) and SSH traffic to the application VM.
* Set all DNS entries to point at my home IP, and hope I don't have too many power failures.

Plan:

1. Create a VM. :heavy_check_mark:
2. Point DNS at it. :heavy_check_mark: 
3. Make sure we can get to it on port 22 :heavy_check_mark:, then port 80 :heavy_check_mark:, then port 443 :heavy_check_mark:.
4. Create accounts on the VM :heavy_check_mark: and try to SSH into it :heavy_check_mark:.
5. Create a static site on the home host, including its certificate, and point external DNS at it :heavy_check_mark:.
6. Create the Postgres VM :heavy_check_mark:.
7. Install Postgres and get it running (the horror, the horror) :heavy_check_mark:.
8. Disable ssh logins with password :heavy_check_mark: (https://www.cyberciti.biz/faq/how-to-disable-ssh-password-login-on-linux/).
8. Create one of the applications and get it running. :heavy_check_mark: 

## Next Steps

So that's all great, but how do we build new sites that use a newer OS?

* The Nginx proxy is in the VM so we have to switch everyone at once. Maybe that's not so bad.
* Alternatives?
* Put the proxy on the host -- significant changes to the Nginx config files.
* Put the proxy in another VM -- same.
* Upgrade all the apps at once. Three apps and one static site. Ace, outages, infragua, plazachapina. This isn't out of reach.
    * Upgrade the Rails version all the way, then upgrade Ruby for the O/S.
* Remember that we need a story for the certificates. With a longer outage we just create the new certificates on the new VM. Or we can copy the certificates from the old host -- doable, but enough of a pain that we would need to script it if we're just moving one site. But it we're moving the whole server, this is the preferred option. Or look into the other ways of authenticating that you own the site -- I'm not sure I like this. The plug-ins seem to be DNS-provider-specific, or you can do it manually, but maybe you don't have auto-renewal anymore. Copy is a known solution (but you can't `rsync` because some of the files are only readable by root).

## Upgrade to 20.04

1. Build the machine (a-20-04) :heavy_check_mark: 
1. Copy my credentials -- you can push them to the new one, but not pull them from the old one, because the old one needs the credentials. Maybe I could have used the `-A` flag to forward authentication to my desktop. :heavy_check_mark: 
1. Make `carrillo`. :heavy_check_mark: 
1. Copy carrillo's credentials. :heavy_check_mark: 
1. Disable SSH with password. :heavy_check_mark: 
1. Download and run `build.sh`. :heavy_check_mark: 
1. Upgrade Rails apps to 20.04 version of Ruby (2.7.0).
    * chapina. :heavy_check_mark:
    * outages.
    * acedashboard.
1. Create apps on new server (Nginx configs, systemd stuff, directories for apps). :heavy_check_mark: 
1. [When we're ready to move] Copy letsencrypt directory (do when moving so a renewal doesn't get lost). :heavy_check_mark: but I'll have to do it again.
1. Deploy apps on 20.04.
