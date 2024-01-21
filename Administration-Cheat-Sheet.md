## SSH

To check that you've really prevented login with a password:

```
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password <user>@<server>
```

To test that you've correctly added a new key on both the client and the server:

```
ssh -o "IdentitiesOnly=yes" -i .ssh/<private key file name> <user>@<server>
```

A good page on key management for SSH (client-side): https://www.brandonchecketts.com/archives/its-2023-you-should-be-using-an-ed25519-ssh-key-and-other-current-best-practices.

There are lots of places that correctly tell you how to set up passwordless login, but there are a couple of steps and you have to get them all right. Also, it looks like the latest Ubuntu 22.04 may have added a file in `/etc/ssh/sshd_config.d` that also had to be edited. WTF?


## Nginx
Reload configs: `sudo nginx -s reload`  
If it doesn't autostart on boot: `sudo systemctl enable nginx`  
Don't forget to check status when problems: `sudo systemctl status nginx`  

## Puma
