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
| | Many people do this. Should I learn how hard it is or isn't? | There were network tweaks in 20.04. Am I sure I can figure them out? |
| | If I figure this out, I can go for four years without upgrading. Otherwise, why am I waiting? I should just do each upgrade every two years as it come available. | In the past I've seen weird shit with `libvirt` or KVM/Qemu where stuff didn't work one day and the next day it does. How do I control for this? |

## Fresh Install

* Do I need keys to restore from backup? I don't think so, but I better check.
* What do I even have on the server, aside from the VMs? A bit of stuff in my `~reid`. Quite a bit of stuff, but it mostly looks like shit I was scared to delete since forever, e.g. `vmhost01` days.
* The server backup doesn't include the VMs, so I have to restore each of them from backup. But they're like a backup of an existing system, so the process will be tedious: Build a new VM, restore the VM from backup, get it running.
