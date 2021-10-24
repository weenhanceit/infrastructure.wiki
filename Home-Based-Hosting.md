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
