Memory before creating a VM for Docker:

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

1. Created the VM from 22.04.3.
1. Installed Docker as part of the installation.
1. Wanted to add `reid` to the `docker` group, but the group didn't exist.
1. Do the steps [here](https://docs.docker.com/engine/install/linux-postinstall/).
1. `sudo groupadd docker`.
1. `sudo usermod -aG docker $USER`.
1. Then, because Fuck Canonical:
    ```
    sudo snap disable docker
    sudo snap enable docker
    ```
1. Log out and back in.
1. `docker run hello-world`.


