## TL;DR

Upgrade, don're re-install. And trying to create two partitions was a waste.

## As-Built

The upgrade to 22.04 broke the sites. I re-installed `libvirt-daemon` and they magically started working.

The upgrade to 24.04 went without a hitch. Well, except that I had to do the now traditional:

```
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
```

I discovered that Lime Survey was broken. It looks like the database upgrade broke it.

## Options

* Wait for 24.04.1 and upgrade (~August).
* Fresh install of 24.04 and restore from backup.

| Approach | For | Against |
| --- | --- | --- |
| Upgrade | Know the process. | Less of a window to make the move. |
| | Two upgrades, but I can do one now and figure things out. | Two upgrades, since the server is at 20.04. |
| | Release better debug/issues known. | There's always the risk that something is broken and no one has found a solution, because no one does upgrades. |
| Fresh Install | More of a window to make the move, but once it gets to August why wouldn't I upgrade? | Risk that I can't restore from backup.
| | Forces me to understand the configuration of the server. | Requires me to understand the configuration of the server. |
| | Many people do this. Should I learn how hard it is or isn't? | There were network tweaks in 20.04. Am I sure I can figure them out? Yeah, I think I have these well-enough documented. There's some stupidity around the symlink to `/etc/resolv.conf`. |
| | If I figure this out, I can go for four years without upgrading. Otherwise, why am I waiting? I should just do each upgrade every two years as it come available. | In the past I've seen weird shit with `libvirt` or KVM/Qemu where stuff didn't work one day and the next day it does. How do I control for this? |

## Fresh Install

* Do I need keys to restore from backup? I don't think so, but I better check.
* What do I even have on the server, aside from the VMs? A bit of stuff in my `~reid`. Quite a bit of stuff, but it mostly looks like shit I was scared to delete since forever, e.g. `vmhost01` days.
* The server backup doesn't include the VMs, so I have to restore each of them from backup. But they're like a backup of an existing system, so the process will be tedious: Build a new VM, restore the VM from backup, get it running.
* Currently, `/var` is on another file system. `/` is on `/dev/sda2` and `/var` is on `/dev/sda3`.
* Fuck. This "put root on a separate file system" is a crock of shit. There are so many things that might not work right: All the stuff I upgrade will put stuff on a `/var` on the main device, and then I'll have all sorts of stuff our of sync. I'll have to, at the least, mount my file system at `/var`, and how do I delete what was created by the upgrade? I guess I move the newly installed directory, and then copy it over if, without removing anything that was there already.
* OR, I build the new, then mount only the `libvirt` stuff on `/dev/sda3`. But that pretty much locks me in to having lots of unused space for other things.
* I think the people recommend a clean install are full-of-shit tech bros who like to gate-keep everything. Fucking assholes. There is so much shit to get you back to a working system, if you're actually doing something with your system that isn't in `/home`.

## Why Are Separate File Systems a Waste?

* You have to guess what you want to put on a file system.
* That means you have a pretty good idea of the underlying software -- it's not just a blanket thing.
* Once you start splitting up the disk, you get into the space utilization guessing issue.
* It would make sense to, for example, put your databases somewhere accessible.
