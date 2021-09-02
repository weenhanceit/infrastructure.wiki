It's too hard to go all at once to a Docker solution for hosting. Try just doing something similar to what we have on Amazon.

The high-level architecture is:

* A VM for Postgres.
* A VM for applications, built just like the VM we built on Amazon, but a bit bigger in RAM.
* Another VM for applications, with Ubuntu 20.04. (Later, but need to consider it for sizing now.)
* Eventually, another VM for trying Docker solutions.
* The router routes incoming HTTP(S) and SSH traffic to the application VM.
* Set all DNS entries to point at my home IP, and hope I don't have too many power failures.

First step is to create a VM and make sure we can get to it on port 22, then port 80, then port 443.
