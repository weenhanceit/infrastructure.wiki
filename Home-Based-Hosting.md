It's too hard to go all at once to a Docker solution for hosting. Try just doing something similar to what we have on Amazon.

The high-level architecture is:

* A VM for Postgres. The internet suggests 2 GB RAM minimum, but also suggests using less is fine, especially if your total amount of data is never going to get that big. 
* A VM for applications, built just like the VM we built on Amazon, but a bit bigger in RAM. The current AWS machine has 8 GB disk and 1 GB RAM.
* Another VM for applications, with Ubuntu 20.04. (Later, but need to consider it for sizing now.)
* Eventually, another VM for trying Docker solutions.
* The router routes incoming HTTP(S) and SSH traffic to the application VM.
* Set all DNS entries to point at my home IP, and hope I don't have too many power failures.

Plan:

1. Create a VM and make sure we can get to it on port 22, then port 80, then port 443.
2. Create accounts on the VM and try to SSH into it.
3. Create a static site on the home host, including its certificate, and point external DNS at it.
3. Create the Postgres VM.
4. Install Postgres and get it running (the horror, the horror).
6. Create one of the applications and get it running.
