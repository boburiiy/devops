# Incus Cheat Sheet

**A practical CLI reference for containers and virtual machines**  
Commands use the local Incus server unless a remote is shown. Replace values in `<angle brackets>` with your own. Most commands accept `--help`.

## 1. First run and help

```sh
incus version                    # client and server versions
incus info                       # server details and resources
incus admin init                 # interactive initial setup (first run)
incus list                       # list instances
incus help                       # command overview
incus <command> --help           # command-specific help
```

Initialization configures storage and networking; choices depend on your host. On a remote server, use `incus remote list` and `incus remote add` to configure access.

## 2. Create and inspect instances

```sh
incus image list images:          # browse public images
incus launch images:debian/12 web # create and start a container
incus launch images:ubuntu/24.04 u1 --vm  # create a VM
incus init images:debian/12 blank # create stopped; start later
incus list                       # NAME, STATE, IPV4, TYPE
incus info web                   # detailed instance information
incus config show web --expanded # effective config including profiles
```

Common launch options:

```sh
incus launch images:debian/12 app \
  --config limits.cpu=2 --config limits.memory=2GiB
incus launch images:debian/12 app2 --profile default --storage default
```

`launch` creates and starts. `init` creates without starting. `--vm` requests a virtual machine; without it, the instance is a container.

## 3. Lifecycle

```sh
incus start <instance>
incus stop <instance>                # graceful stop
incus stop <instance> --force        # immediate stop
incus restart <instance>
incus pause <instance>
incus resume <instance>
incus rename <old-name> <new-name>
incus delete <instance>              # deletes the instance
```

Destructive: `incus delete` removes the instance and its root volume. Export or snapshot anything you need first.

## 4. Shell access and file transfer

```sh
incus exec <instance> -- bash        # interactive shell (if installed)
incus exec <instance> -- sh
incus exec <instance> -- apt-get update
incus exec <instance> -- env          # run a command
incus file pull <instance>/etc/os-release ./os-release
incus file push ./script.sh <instance>/root/script.sh
incus console <instance>              # VM console; Ctrl+a then q to detach
```

For shell pipelines, quote carefully: the command after `--` runs inside the instance. `incus exec` and file transfer work directly for containers; VM access may require the Incus agent to be installed and running.

## 5. Snapshots, copies, and images

```sh
incus snapshot create <instance> <name>
incus snapshot list <instance>
incus snapshot restore <instance> <name>
incus snapshot delete <instance> <name>
incus copy <source> <copy>             # copy locally
incus copy <source> <remote>:<copy>    # copy to a remote
incus publish <instance> --alias <image-alias>
incus image list
```

A snapshot is a point-in-time recovery option, not an independent backup. Keep important backups off the same server or storage pool.

## 6. Configuration, devices, profiles

```sh
incus config show <instance>
incus config get <instance> limits.cpu
incus config set <instance> limits.cpu 2
incus config set <instance> limits.memory 2GiB
incus config unset <instance> limits.cpu
incus config edit <instance>

incus profile list
incus profile show default
incus profile create dev
incus profile edit dev
incus profile add <instance> dev
incus profile remove <instance> dev
```

Profiles hold reusable config and devices. Multiple profiles apply in order; instance-specific settings override profile values. `incus config show <instance> --expanded` shows the final combined config.

## 7. Networks and storage

```sh
incus network list
incus network show incusbr0
incus storage list
incus storage show <pool>
incus storage volume list <pool>
```

Attach a host directory as a disk device:

```sh
incus config device add <instance> shared disk \
  source=/host/path path=/mnt/shared
incus config device remove <instance> shared
```

Network and storage creation depend on your host and driver. Review `incus network --help` and `incus storage --help` before changing shared server resources.

## 8. Remotes and projects

```sh
incus remote list
incus remote add <name> <server-address>
incus remote switch <name>
incus list <remote>:
incus launch images:debian/12 <remote>:<instance>
incus project list
incus project switch <project>
```

Remote syntax is commonly `<remote>:<instance>`; image remotes such as `images:` are image servers. Remote setup may require a trust token or certificate depending on server configuration.

## 9. Quick troubleshooting

```sh
incus list --format yaml          # machine-readable listing
incus info <instance>             # state and details
incus events                      # live event stream
incus monitor                     # server events/logs
incus operation list              # background operations
incus operation show <id>
incus warning list
incus version
```

If an instance will not start, check its state and recent server events, then inspect config, profiles, network, and storage. Use `--debug` on a command for client-side detail.

## Safe habits

- Check the target before `delete`, `snapshot restore`, or config changes.
- Use `--expanded` when inherited profile settings might explain behavior.
- Keep a separate backup for anything important; snapshots share the server's failure domain.
- Start with `incus <command> --help` because available options vary by command and release.

## Official references

- [Incus documentation](https://linuxcontainers.org/incus/docs/main/)
- [Command reference](https://linuxcontainers.org/incus/docs/main/reference/manpages/incus/)
- [First steps tutorial](https://linuxcontainers.org/incus/docs/main/tutorial/first_steps/)
